# nfc_read — ePassport reader + Passive Authentication

왜 시작했고 무엇을 했는지는 [PROJECT_LOG.md](PROJECT_LOG.md)에 기록되어 있어요.

Two halves of one project:

| Folder | What | Stack | Docs |
|---|---|---|---|
| [`ios/`](ios/) | iPhone app: scans MRZ, reads the chip over NFC, shows the data, sends DG1/DG2/SOD to the server | SwiftUI, NFCPassportReader, XcodeGen | — |
| [`server/`](server/) | Verification API: data-group hashes, SOD signature, CSCA chain | Java 21, Spring Boot 4.1, JMRTD, Bouncy Castle | [README](server/README.md) · [DESIGN](server/DESIGN.md) · [DEPLOY_HANDOFF](server/DEPLOY_HANDOFF.md) |

## iOS (build & install from the CLI)
```bash
cd ios && xcodegen generate && xcodebuild -project PassportReader.xcodeproj -scheme PassportReader -destination 'generic/platform=iOS' -derivedDataPath build/DerivedData -allowProvisioningUpdates build
```
Then `xcrun devicectl device install app ...` / `process launch` for the connected iPhone.

## Server
```bash
cd server && ./gradlew test && ./gradlew bootRun     # http://localhost:8080
```
Java comes from Homebrew `openjdk@21`; `JAVA_HOME` is exported in `~/.zshrc`.

## VS Code
Open this folder. `.vscode/settings.json` points the Java extension at the JDK and enables nested Gradle projects, so `server/` imports automatically. Run the server with the "server: passport-validate (bootRun)" launch configuration.
