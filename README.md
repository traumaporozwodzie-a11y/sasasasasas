# Prosta Flutter apka

To jest minimalny projekt Flutter. Aplikacja pozwala wybrać jedną z trzech opcji:

- lubisz star wars → pokazuje „ju łin”
- lubisz star trek → pokazuje „ju lus”
- lubisz indiana jones → pokazuje „ju lus”

## Instrukcja budowy APK

1. Zainstaluj Flutter: https://docs.flutter.dev/get-started/install
2. W terminalu przejdź do folderu projektu:
   ```bash
   cd my_simple_app
   flutter pub get
   flutter build apk --release
   ```
3. Gotowy plik APK znajdziesz tutaj:
   `build/app/outputs/flutter-apk/app-release.apk`
