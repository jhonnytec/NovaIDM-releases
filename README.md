# NovaIDM — versões publicadas

Este repositório tem **só os instaladores** do NovaIDM. Não há código aqui.

- **Android:** cada versão é um Release `android-<versão>` com dois arquivos:
  - `NovaIDM-<versão>-A.apk`, para o celular (arm64);
  - `NovaIDM-<versão>-B.apk`, para o BlueStacks (x86_64).
- **`version.json`:** diz qual é a versão mais nova. O app lê esse arquivo para avisar que há atualização,
  baixa o `.apk` certo e confere o SHA-256 antes de instalar.

Não edite à mão: quem publica é o `scripts/publish-android-release.ps1` do repositório do app.
