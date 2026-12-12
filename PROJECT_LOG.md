# 프로젝트 기록 — 아이폰으로 전자여권 읽고 진위 검증하기

> 이 문서는 "왜 시작했고, 뭘 목표로 했고, 지금까지 뭘 했는지"를 남기는 기록이에요.
> 설계·실행 방법은 각 폴더의 문서([server/DESIGN.md](server/DESIGN.md), [server/README.md](server/README.md), [server/DEPLOY_HANDOFF.md](server/DEPLOY_HANDOFF.md))에 있고, 여기는 흐름과 결정만 적어요.
> 새로운 일이 생기면 §4 타임라인과 §6 현재 상태를 갱신하면 됩니다.

---

## 1. 왜 시작했나

전자여권(ePassport) 안에는 NFC 칩이 있고, 거기에 인적사항(DG1)·얼굴 사진(DG2)·그리고 발급국이 전자서명한 보안 객체(EF.SOD)가 들어 있어요.
칩을 **읽는 것**과 읽은 데이터가 **진짜인지 확인하는 것**은 다른 문제예요.

- 읽기만 하면: "이 칩에 이런 데이터가 있다"까지만 알 수 있어요.
- 검증까지 하면: 데이터가 변조되지 않았고(해시), 발급기관이 서명했고(전자서명), 그 발급기관이 신뢰할 수 있는 기관인지(CSCA 체인)까지 확인할 수 있어요. ICAO 9303에서 **Passive Authentication(PA)**이라고 부르는 절차예요.

이걸 **내 손에 있는 도구(아이폰 + Mac + 내 여권)만으로 끝까지 한 번 만들어 보자**는 게 출발점이에요. 라이브러리가 어디까지 해 주고 어디부터 직접 해야 하는지, 각 단계에서 실제로 어떤 데이터가 나오는지를 눈으로 확인하는 PoC(개념 검증)예요.

## 2. 목표

처음에 두 단계로 나눴어요.

| 단계 | 목표 | 완료 기준 | 상태 |
|---|---|---|---|
| **1단계 (Swift)** | 아이폰 NFC로 한국 전자여권 칩을 읽어 화면에 표시 | 내 여권 정보가 화면에 나온다 (= "읽기 성공", 아직 "진위 검증"은 아님) | ✅ 2026-10-04 |
| **2단계 (Java)** | 읽은 DG1·SOD(+DG2)를 서버가 검증 | 정상 데이터는 통과, 변조 데이터는 실패, CSCA 없으면 "미확인"으로 구분 | ✅ 2026-10-04 (합성·실물 모두 확인, 한국 CSCA는 미적용) |

검증 결과는 세 항목으로 나눠 보기로 했어요.
```
데이터 해시:   일치 / 불일치            → dataIntegrity  MATCH / MISMATCH
전자서명:     유효 / 무효              → signature      VALID / INVALID
발급기관 신뢰: 확인 / 미확인 / 실패     → issuerTrust    TRUSTED / UNVERIFIED / FAILED
```

## 3. 전체 그림

```
[iPhone — ios/]                                   [Mac — server/]
 ① 카메라로 MRZ 스캔 (Vision OCR, 체크디지트 검증)
 ② MRZ 키로 BAC/PACE → NFC로 DG1·DG2·SOD 읽기
 ③ {dg1, sod, dg2} Base64 JSON 생성
 ④ GET  /api/v1/passport/health  ───────────────▶  서버 살아있나, CSCA 몇 개 있나
 ⑤ POST /api/v1/passport/verify  ───────────────▶  SOD 파싱 (JMRTD)
                                                    ⑤ DG 해시 대조           → MATCH/MISMATCH
                                                    ⑥ SOD 서명 검증 (BC CMS)  → VALID/INVALID
                                                    ⑦ DS 인증서 → CSCA 체인   → TRUSTED/UNVERIFIED/FAILED
 결과 화면 (7단계 파이프라인 뷰)  ◀────────────────  JSON 응답
```

## 4. 타임라인

### 2026-10-04 — 하루에 1·2단계 모두

**오전~오후: 1단계, iOS 읽기**
- SwiftUI + NFCPassportReader 2.3.3로 앱 작성. XcodeGen으로 프로젝트 생성, Xcode GUI 없이 CLI로 빌드·설치(`xcodegen` → `xcodebuild` → `devicectl`).
- NFC Tag Reading은 유료 개발자 계정이 필요해서 팀 `C7N9686FJW`로 서명.
- 여권번호·생년월일·만료일을 입력해 MRZ 키를 만들고, 실물 여권을 아이폰 16 Pro로 읽는 데 성공. DG1(인적사항)·DG2(사진)·SOD(서명 객체) 원본 바이트를 메모리에 보관.
- 앱 UI는 영어로.

**오후: 2단계 설계 → 구현**
- 설계 문서([server/DESIGN.md](server/DESIGN.md)) 작성 후 결정: VS Code(IntelliJ 대신), Gradle, 당장은 테스트 CSCA만, DG2 포함, 앱 HTTP 연동 전에 공유 시트 + curl로 먼저.
- Java 설치: Temurin cask는 sudo 비밀번호가 필요해 실패 → Homebrew `openjdk@21`로 설치, `JAVA_HOME`을 zshrc에 등록. VS Code에 Java/Spring Boot/Gradle 확장 설치.
- Spring Boot 4.1.1 (start.spring.io가 3.x를 더 제공하지 않음) + JMRTD 0.8.9 + Bouncy Castle 1.86.
- 검증 로직: SOD 파싱은 JMRTD, 서명 검증은 Bouncy Castle `CMSSignedData`(messageDigest 속성 대조 + 서명 검증을 한 번에, RSA/RSA-PSS/ECDSA 자동), 체인 검증은 JDK PKIX.
- **실물 여권 없이도 전 경로를 테스트**하기 위해 테스트 CSCA → DS → SOD를 합성하는 픽스처 작성. 14개 테스트 통과(정상 PASS, CSCA 없음 UNVERIFIED, DG1/DG2/서명 변조 FAIL, 타 CSCA FAILED, 400/422).
- curl로 세 가지 종합 판정(PASS / UNVERIFIED / FAIL) 확인.
- iOS에 JSON 내보내기(ShareLink) 추가.

**저녁: 앱 ↔ 서버 연동, 실물 여권 end-to-end** *(별도 세션)*
- 카메라 MRZ 스캐너 추가(Vision OCR, OCR-B 혼동 문자 보정, 체크디지트로 확정) → 수동 입력 없이 NFC 시작.
- `VerificationClient`(health + verify), 7단계 `PipelineView`, 서버 주소 설정(Advanced) 추가. 서버에 `/health` 엔드포인트 추가.
- 같은 Wi-Fi에서 **실물 여권으로 1~6단계 통과**: NFC 접속, DG 읽기, JSON, 서버 응답, 무결성 MATCH, 서명 VALID. 7단계 발급기관 신뢰만 FAILED — 한국 CSCA가 없어서. (결과 시각화: `server/samples/verify-result-*.html`, 개인정보 포함이라 저장소 제외)
- 배포 핸드오프 문서 작성([server/DEPLOY_HANDOFF.md](server/DEPLOY_HANDOFF.md)).

**저녁: 폴더 정리**
- `works/passport_validate`를 `works/nfc_read/server`로 옮기고 iOS는 `nfc_read/ios`로. 루트에 README·.gitignore·.vscode. 옮긴 뒤 서버 테스트 14개, iOS 디바이스 빌드 재확인.

**밤: 한국 CSCA 적용 → 실물 여권 PASS**
- 독일 BSI 공개 마스터리스트(`DE_ML_2026-08-19`, 119개국 608개 CSCA)를 `server/csca/`에 넣음. 한국 CSCA 3개 포함(CSCA-KOREA 2020~2035, CSCA-KOREA-2025 + 링크 인증서).
- `.ml` 파서 버그 발견·수정: `CscaTrustStore` 빈이 `BouncyCastleConfig`의 `@PostConstruct`보다 먼저 만들어져 "no such provider: BC"로 파일을 건너뛰고 있었음. `MasterListParser.parse()` 첫 줄에서 `BouncyCastleConfig.register()` 호출로 해결. 테스트 14개 통과.
- 삽질: 서버 재시작 때 이전 프로세스가 8080을 계속 잡고 있어 새 서버가 못 뜨고, 옛 서버가 FAILED를 돌려줌. `lsof -iTCP:8080`으로 PID 확인 후 kill.
- 실물 여권 JSON → **overall PASS** (MATCH / VALID / TRUSTED, 앵커 `CN=CSCA-KOREA`). 여권 DS의 AKI `4C:32:4F:…`가 CSCA-KOREA(2020)의 SKI와 일치.

## 5. 결정 기록 (왜 그렇게 했나)

| 결정 | 이유 |
|---|---|
| 검증을 폰이 아니라 **Java 서버**에서 | 라이브러리에 온디바이스 `verifyPassport`도 있지만, 서버 검증이 보안상 정석이고 원래 계획(JMRTD 공부)과 맞음 |
| **DG1+DG2+SOD** 모두 전송 | PA만 하려면 DG1+SOD로 충분하지만, DG2를 보내면 사진 해시까지 대조되어 코드 차이 거의 없이 검증 범위가 넓어짐 |
| 서명 검증에 JMRTD 대신 **Bouncy Castle CMS** | JMRTD는 서명만 검사하고 messageDigest 속성 대조를 안 함. BC는 둘 다 하고 알고리즘도 자동 처리 |
| 해시 대상은 **EF 파일 전체 바이트** | ICAO 9303 Part 10 규정. Swift의 `getDataGroup(.DG1).data`가 바로 그 바이트 |
| CSCA 없으면 **UNVERIFIED**(FAILED 아님) | "신뢰 정보가 없음"과 "신뢰 체인이 깨짐"은 다른 상태. 원래 완료 기준에도 "미확인 구분"이 명시됨 |
| 합성 여권 픽스처로 테스트 | 실물 여권은 TRUSTED 경로를 테스트할 수 없음(CSCA 없음). 테스트 CSCA를 직접 만들면 전 경로 자동 테스트 가능 |
| VS Code, Gradle, CLI 빌드 | 이미 설치되어 있고 GUI 왕복이 없음. Gradle wrapper라 추가 설치 불필요 |
| 요청 바디를 로그/디스크에 남기지 않음 | MRZ는 개인정보. `samples/`는 gitignore |

## 6. 현재 상태 (2026-10-04 기준)

- ✅ 아이폰에서 MRZ 스캔 → NFC 읽기 → 서버 검증 → 7단계 결과 표시까지 **실물 여권으로 동작**
- ✅ 무결성 MATCH, 서명 VALID 확인됨 → 내 여권 데이터는 변조되지 않았고 서명도 유효
- ✅ 발급기관 신뢰: BSI 마스터리스트의 한국 CSCA로 **TRUSTED → overall PASS** (2026-10-04 밤). `.ml` 파서도 실제 파일로 검증됨
- ⚠️ 서버는 Mac LAN에서만 접근 가능. 셀룰러·외부에서 쓰려면 배포 필요 (DEPLOY_HANDOFF 참고)
- ⚠️ 아직 git 저장소 아님

## 7. 다음 할 일

1. **서버 배포** (Fly.io 추천) + HTTPS + API 키 헤더. 상세는 DEPLOY_HANDOFF
2. git init, 첫 커밋 (samples/, csca/*.cer, build/는 gitignore 확인)
3. 선택: Active Authentication(DG15, 칩 복제 탐지), CRL/마스터리스트 서명 검증, DS 인증서 유효기간을 판정에 반영할지

## 8. 배운 것 / 삽질 기록

- **읽기 ≠ 검증.** 칩을 읽어도 SOD를 검증하기 전엔 "진짜"라고 말할 수 없고, CSCA가 없으면 서명이 유효해도 "누가 서명했는지"는 모른다.
- Temurin cask는 `.pkg` 설치라 sudo가 필요. 비대화형에선 `openjdk@21` 포뮬러가 편함(keg-only라 `JAVA_HOME` 직접 지정).
- Spring Boot 4: 스타터 이름이 `spring-boot-starter-webmvc`, `RestClient.Builder` 빈이 기본 제공 안 됨.
- X.500 `C=`는 2글자(ISO 3166-1), MRZ 국가코드는 3글자(ICAO). 테스트 인증서 만들 때 섞으면 안 됨.
- Spring 빈에 public 생성자가 여러 개면 `@Autowired`로 하나를 지정해야 함.
- iOS 프로젝트 폴더를 옮기면 `build/DerivedData` 안의 SwiftPM 아티팩트가 옛 절대경로를 기억해서 빌드 실패 → 지우고 다시 빌드.
- NFC 읽기 실패의 가장 흔한 원인은 MRZ 키 오타 → 카메라 OCR + 체크디지트 검증으로 해결.

## 9. 참고 경로

| 무엇 | 어디 |
|---|---|
| iOS 소스 | `ios/Sources/` — ContentView, MRZScannerView, PassportReaderViewModel, VerificationClient, PipelineView, PassportDetailView |
| 서버 소스 | `server/src/main/java/dev/joonselim/passport/` — api/, verify/, trust/, config/ |
| 테스트 픽스처 | `server/src/test/.../fixture/SyntheticPassport.java`, `./gradlew exportSample` |
| CSCA 저장소 | `server/csca/` (현재 테스트 CSCA 1개) |
| CSCA 출처 | BSI 독일 마스터리스트 `https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/ElekAusweise/CSCA/GermanMasterList.html` (zip → `.ml`) |
| 실물 샘플 JSON | `~/Downloads/passport-*.json` (개인정보, 저장소 밖) |
| Java 환경 | Homebrew `openjdk@21`, `JAVA_HOME`은 `~/.zshrc`와 `.vscode/settings.json` |
