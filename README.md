[README.md](https://github.com/user-attachments/files/36566382/README.md)
# Pilot ATC — update 0.2.0

## Included in this update
- Settings > About app contains the supplied Persian creator line, English creator name, position and email.
- Store contains three navigable categories: Aviation Books, Pilot Accessory, Training Material.
- Store and category pages display `COMING SOON` and `بزودی محصولات بارگزاری میشود`.
- App display name is `Pilot ATC` and a simple navy-blue square launcher icon with a yellow top-view aircraft is configured for Android/iOS.
- GitHub Actions workflow builds a release APK and uploads it as `pilot-atc-release-apk`.

## Important store publishing note
The three categories and navigation are implemented in the app. Publishing products remotely without releasing a new app version requires a connected backend (database + file storage) and a secure administrator upload panel. Those services require an owner-controlled project/account and credentials; none were present in the supplied source project. Therefore this package does not claim that remote product uploads are already live. Once a backend is connected, product additions can appear in the existing app without a new APK.

## Build APK with GitHub Actions
1. Copy the project contents into the repository root (preserve `.github/workflows/build-apk.yml`).
2. Push to `main` or `master`, or manually run **Actions → Build Pilot ATC APK → Run workflow**.
3. Open the successful workflow run and download artifact `pilot-atc-release-apk`.

The APK is at `build/app/outputs/flutter-apk/app-release.apk` inside the build job and is also uploaded as a GitHub Actions artifact.

## Local build
Requires Flutter stable and Android SDK:
```bash
flutter create --platforms=android .
flutter pub get
dart run flutter_launcher_icons
flutter build apk --release
```
