# Gaviões Carapicuíba — Treino ACSM 2026 (Android APK)

Projeto Android nativo (WebView + Java/Gradle) pronto para gerar o `.apk`.

## Opção 1: Gerar APK automaticamente sem instalar nada no PC (GitHub Actions)
1. Crie um repositório gratuito no GitHub e envie os arquivos deste `.zip`.
2. Vá na aba **Actions** -> **Build Android APK** -> **Run workflow**.
3. Ao finalizar (~2 minutos), baixe o arquivo `app-debug.apk` em **Artifacts** e instale no seu celular Android.

## Opção 2: Compilar localmente no Android Studio
1. Abra a pasta `android/` no **Android Studio**.
2. Aguarde a sincronização do Gradle.
3. No menu superior, clique em **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
