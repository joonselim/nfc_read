# nfc_read — 전자여권 NFC 읽기 + 진위 검증 (프로젝트 전체 정리)

작성: 2026-10-04 · 상태: 1·2·3단계 완료 + 한국 CSCA 적용(실물 여권 PASS), 서버 배포 남음

---

## 1. 왜 시작했나

전자여권(ePassport)에는 NFC 칩이 들어 있고, 그 안에 **여권 사진면과 같은 정보(이름·여권번호·생년월일·만료일)와 얼굴 사진**이 들어 있다. 이 데이터는 발급국(한국은 외교부)이 **전자서명**해 두었기 때문에, 칩에서 읽은 바이트를 검증하면 "이 여권 데이터는 위변조되지 않았고, 진짜 발급기관이 서명한 것"임을 **사진면을 눈으로 보는 것보다 훨씬 강하게** 확인할 수 있다.

이 프로젝트는 그걸 **처음부터 끝까지 직접 돌려보는 PoC**다:

1. 아이폰으로 실제 여권 칩을 읽고 (1단계)
2. 읽은 원본 바이트를 서버에서 ICAO 표준 방식(Passive Authentication)으로 검증하고 (2단계)
3. 앱에서 서버까지 한 번에 이어지는 흐름을 만든다 (3단계)

> 세 단계 모두 2026-10-04 하루에 실제 여권(한국 여권)으로 동작 확인했다.

---

## 2. 한눈에 보는 구조

```
nfc_read/
├── README.md               빌드/실행 요약
├── PROJECT_OVERVIEW.md     ← 이 문서
├── .vscode/                VS Code 설정 (Java 확장이 server/를 자동 임포트)
├── ios/                    1·3단계 — iPhone 앱 (SwiftUI)
└── server/                 2단계 — 검증 API (Java / Spring Boot)
```

### 데이터 흐름

```
 iPhone (ios/)                                      Mac 또는 서버 (server/)
 ─────────────────────────────────────────          ───────────────────────────────────────
 ① 카메라로 MRZ 두 줄 OCR
      └ 여권번호·생년월일·만료일 추출, 체크디지트 검증
 ② 확인 화면 (사용자가 여권과 대조)
 ③ NFC: MRZ 키로 BAC/PACE 인증 → 칩 열림
 ④ EF.COM, DG1(인적사항), DG2(얼굴), SOD(서명) 읽기
 ⑤ Base64 JSON {dg1, dg2, sod} 생성
 ⑥ GET  /api/v1/passport/health  ───────────────▶  살아있는지 확인
 ⑦ POST /api/v1/passport/verify  ───────────────▶  ⑧ SOD 파싱 (CMS SignedData)
                                                    ⑨ 무결성: hash(DG1), hash(DG2) == SOD 안의 해시?
                                                    ⑩ 서명: DS 인증서 공개키로 SOD 서명 검증
                                                    ⑪ 신뢰: DS 인증서 → CSCA(국가 루트) 체인
 ⑫ 7단계 파이프라인 + 결과 화면  ◀──────────────  { overall, checks, details }
```

### 왜 이 모양인가 (결정 기록)

| 결정 | 이유 |
|---|---|
| iOS 네이티브 (SwiftUI) | NFC ISO7816 읽기는 iPhone 네이티브 API(CoreNFC)로만 가능. 웹/크로스플랫폼 불가 |
| NFCPassportReader 라이브러리 | BAC/PACE 암호화 통신·DG 파싱을 직접 구현하면 수천 줄. 검증된 오픈소스 사용 |
| 검증을 서버(Java)에서 | 운영 관점에서 신뢰 판정은 클라이언트가 아니라 서버가 해야 함. 라이브러리에 온디바이스 검증도 있지만 쓰지 않음 |
| Java + JMRTD + Bouncy Castle | JMRTD가 ICAO 9303 파서의 사실상 표준. CMS/PKIX는 BC |
| XcodeGen (`project.yml`) | `.xcodeproj`를 생성물로 취급 → CLI만으로 빌드·설치. Xcode GUI 안 씀 |
| 앱 UI 영어 | 사용자 요청. 대화는 한국어 |
| 카메라 MRZ 스캔 | 칩을 열려면 여권번호·생년월일·만료일 키가 **반드시** 필요. 타이핑을 없애려면 OCR이 유일한 방법 |
| MRZ 3회 합의 + 확인 화면 | 체크디지트가 맞아도 글자 하나가 바뀐 채 통과할 확률이 있어서, 같은 값이 3번 나와야 통과시키고 사용자가 한 번 더 확인 |
| 모노레포 | 처음엔 `nfc_read/`(iOS)와 `passport_validate/`(Java)로 분리 → 2026-10-04 저녁 `nfc_read/ios`, `nfc_read/server`로 합침 |

---

## 3. ios/ — iPhone 앱

**스택**: iOS 17+, SwiftUI, [NFCPassportReader 2.3.3](https://github.com/AndyQ/NFCPassportReader), Vision(OCR), AVFoundation(카메라), XcodeGen.
**번들 ID**: `com.joonselim.PassportReader` · **Team**: `C7N9686FJW`(유료 개발자 계정, NFC Tag Reading 권한에 필수)

```
ios/
├── project.yml                      XcodeGen 정의. entitlement·권한 문구·Team ID 전부 여기
├── PassportReader.xcodeproj/        생성물 (gitignore). `xcodegen generate`로 재생성
└── Sources/
    ├── PassportReaderApp.swift      @main
    ├── ContentView.swift            메인 화면. Scan → Confirm → NFC → Passport → Verify → Pipeline → Result
    ├── MRZScannerView.swift         카메라 + Vision OCR + MRZParser (TD3 2줄, 체크디지트, 오인식 복구, 3회 합의)
    ├── PassportReaderViewModel.swift read()/verify() 상태머신, 7단계 stage 상태, 에러 문구
    ├── PassportUtils.swift          MRZ 키 생성 + ICAO 체크디지트 (7-3-1 가중치)
    ├── VerificationClient.swift     서버 HTTP 클라이언트 + VerifyResponse 모델
    ├── PipelineView.swift           7단계 스테퍼 UI (iPhone 1~3 / Java server 4~7)
    ├── PassportDetailView.swift     전체 여권 데이터 + DG1/SOD hex + "Export JSON" 공유 버튼
    ├── Info.plist                   NFC AID(A0000002471001/2001), 카메라·로컬네트워크 문구, ATS 예외
    └── PassportReader.entitlements  com.apple.developer.nfc.readersession.formats = TAG
```

**화면 흐름**

| 섹션 | 역할 |
|---|---|
| Scan passport | 카메라 열기. 노란 박스에 사진면 전체. 라이브 인식(3/3) 또는 "Take photo" |
| Confirm MRZ (시트) | OCR 결과 3개 필드를 여권과 대조·수정 → "Looks right — read chip" / "Rescan" |
| (NFC 시트) | iOS 기본 NFC 시트. 진행 메시지는 앱이 넣음 |
| Chip read failed | NFC 실패 시 **Retry NFC read** (같은 키로 재시도, 시도 횟수 표시, 접촉 팁) |
| Passport | 얼굴 사진 + 이름·여권번호·국적·생년월일·만료일 |
| Verify with server | 3~7단계 실행 |
| Pipeline | 7단계 상태 (OK / MATCH / VALID / TRUSTED / UNVERIFIED / FAILED) |
| Verification result | overall + 3개 체크 + DS 인증서 subject/issuer + Re-verify |
| Advanced | 수동 MRZ 입력(폴백), 서버 주소(저장됨) |

**빌드·설치 (CLI, Xcode GUI 불필요)**

```bash
cd ios && xcodegen generate
xcodebuild -project PassportReader.xcodeproj -scheme PassportReader -configuration Debug \
  -destination 'id=<YOUR_DEVICE_UDID>' -derivedDataPath build -allowProvisioningUpdates build
xcrun devicectl device install app --device 55CB0DD3-0A47-5838-A2E1-526972F48C17 build/Build/Products/Debug-iphoneos/PassportReader.app
xcrun devicectl device process launch --device 55CB0DD3-0A47-5838-A2E1-526972F48C17 com.joonselim.PassportReader
```
(기기: iPhone 16 Pro "세준". TestFlight 불필요 — 본인 폰에만 설치)

---

## 4. server/ — 검증 API

**스택**: Java 21 (Homebrew `openjdk@21`), Spring Boot 4.1, Gradle(Kotlin DSL) wrapper, JMRTD 0.8.9, Bouncy Castle 1.86.
상세 설계는 [`server/DESIGN.md`](server/DESIGN.md), 실행법은 [`server/README.md`](server/README.md).

```
server/
├── build.gradle.kts · settings.gradle.kts · gradlew
├── DESIGN.md                설계 문서 (한국어)
├── README.md                실행·API
├── DEPLOY_HANDOFF.md        배포 작업 지시서 (아래 §6)
├── csca/                    CSCA 신뢰 저장소. BSI 마스터리스트(.ml, 608개국 CSCA) + test-csca.cer(합성)
├── samples/                 합성 여권 JSON, 실제 여권 결과 시각화 HTML (개인정보 → gitignore)
└── src/main/java/dev/joonselim/passport/
    ├── api/      VerifyController (GET /health, POST /verify), Request/Response DTO, 예외 매핑
    ├── verify/   PassiveAuthenticationService(오케스트레이션) · SodParser · IntegrityChecker
    │             · SignatureVerifier · IssuerTrustVerifier · CheckStatus · Tlv
    ├── trust/    CscaTrustStore (csca/ 로드: .cer/.crt/.der/.pem/.ml) · MasterListParser
    └── config/   BouncyCastleConfig · TrustStoreProperties
```

**API**

- `GET /api/v1/passport/health` → `{"status":"ok","cscaCertificates":N}`
- `POST /api/v1/passport/verify` · body `{"dg1":B64,"sod":B64,"dg2"?:B64}` → 

| 필드 | 값 | 의미 |
|---|---|---|
| `checks.dataIntegrity.status` | MATCH / MISMATCH | DG 원본 해시 vs SOD에 기록된 해시 |
| `checks.signature.status` | VALID / INVALID | SOD의 CMS 서명을 DS 인증서로 검증 |
| `checks.issuerTrust.status` | TRUSTED / UNVERIFIED / FAILED | DS → CSCA 체인. csca/ 비면 UNVERIFIED, 있는데 안 맞으면 FAILED |
| `overall` | PASS / FAIL / UNVERIFIED | |

**테스트**: `./gradlew test` — 합성 여권(자체 생성 CSCA/DS/SOD)으로 정상·변조·CSCA 유무 14개.

---

## 5. 지금까지 확인된 것 (실제 여권 기준)

| 단계 | 결과 |
|---|---|
| MRZ OCR | 성공. `KOR`→`K0R` 같은 오인식은 파서가 복구 |
| NFC 읽기 | 성공. DG1 93B · DG2 11,507B · SOD 2,080B. 접촉 불량으로 가끔 실패 → Retry 버튼 |
| 무결성 | **MATCH** (SHA-256, DG1·DG2) |
| 서명 | **VALID** (RSASSA-PSS, DS `CN=DS0320220124 1, OU=MOFA, C=KR`) |
| 발급자 신뢰 | **TRUSTED** — BSI 마스터리스트(`DE_ML_2026-08-19`)의 `CN=CSCA-KOREA`(2020~2035)로 체인 성립 → overall **PASS** |
| 앱→서버 직접 통신 | 성공 (같은 Wi-Fi, Mac LAN IP) |

결과 시각화: `server/samples/verify-result-M507M9056.html`

---

## 6. 남은 일

1. **서버 배포** — 폰이 Wi-Fi 밖에서도 붙게. 방법·할 일은 [`server/DEPLOY_HANDOFF.md`](server/DEPLOY_HANDOFF.md) (Fly.io 추천 / Railway·Render / 자체 VM / cloudflared 임시 터널). Tailscale은 설치만 하고 안 쓰기로 함.
2. **API 키** — 공개 URL이면 `X-Api-Key` 헤더 하나는 넣기 (서버 필터 + 앱 헤더 한 줄).
3. (선택) Active Authentication(DG15)로 칩 복제 여부 확인, DG14 칩 인증.

---

## 7. 환경 메모

- Xcode 26.5 + iOS 26.5 플랫폼 (업데이트 후 플랫폼 누락됐던 것 `xcodebuild -downloadPlatform iOS`로 해결)
- Apple 개발자 계정 로그인 + PLA 동의 필요했음 (2026-10-04 처리)
- `JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home` (`~/.zshrc`에 있음)
- 앱의 서버 주소 기본값은 Mac LAN IP(`http://10.2.1.252:8080`). Advanced에서 변경·저장 가능
- 개인정보 주의: `~/Downloads/passport-M507M9056.json`, `server/samples/verify-result-*.html`은 실제 여권 데이터. 저장소에 넣지 말 것
- 예전 폴더 `works/passport_validate/`는 `.gradle` 캐시만 남은 빈 폴더 → 삭제해도 됨
