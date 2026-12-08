# Soul Eater: The Weapon Meister Chronicles — projeto Android

Este pacote contém o jogo web pronto para ser empacotado como aplicativo Android com Capacitor.

## Gerar o APK (precisa de computador com Node.js e Android Studio)
1. Instale Node.js LTS e Android Studio com Android SDK.
2. Extraia este ZIP.
3. Abra um terminal na pasta do projeto e execute:
   ```
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
4. No Android Studio, aguarde a sincronização do Gradle.
5. Para gerar um APK de teste: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. O APK ficará em `android/app/build/outputs/apk/debug/app-debug.apk`.

## O que já está incluído
- Jogo 2D com controles de toque e teclado
- Modo história com 6 capítulos
- Personagens e armas desbloqueáveis
- Treino livre
- Progresso salvo localmente no dispositivo

Observação: este ZIP é o projeto-fonte; não é um APK compilado. A compilação Android exige Android SDK/Gradle.
