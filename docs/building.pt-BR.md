# Compilação

[← Voltar para o README](../README.pt-BR.md) · [English](building.md) · [简体中文](building.zh-CN.md)

Os clientes embutem o **endereço e a impressão digital do certificado do servidor de retransmissão** como padrões na compilação, então [implante o servidor de retransmissão](deploy.pt-BR.md#servidor-de-retransmissão) primeiro e anote a impressão digital do certificado dele.

## Cliente desktop

### Requisitos

| Sistema | Necessita |
|---|---|
| Todos | Rust estável recente (edition 2024), Node.js 20+, CMake (para compilar libopus) |
| Windows | Windows 10/11. O WebView2 geralmente vem com o sistema; se faltar, o instalador baixa e instala |
| macOS | macOS 13 ou posterior e Xcode Command Line Tools (`xcode-select --install`); o CMake pode vir via `brew install cmake` |
| Linux | Dependências do Tauri, arquivos de desenvolvimento do PulseAudio e os plugins GStreamer que o console usa para decodificar vídeo (veja abaixo) |

Debian / Ubuntu:

```bash
sudo apt install build-essential cmake pkg-config libssl-dev libwebkit2gtk-4.1-dev \
  libayatana-appindicator3-dev librsvg2-dev libxdo-dev libpulse-dev \
  gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-libav
```

### Endereço do servidor e impressão digital do certificado

Defina na compilação com as variáveis de ambiente `AIRHAND_SERVER` e `AIRHAND_SERVER_FP`, ou altere os padrões em `client/src-tauri/src/config.rs`:

- Sem `AIRHAND_SERVER`, o cliente conecta em `127.0.0.1:4433`
- Uma impressão digital malformada (deve ter 64 dígitos hexadecimais; `:` e espaços são permitidos) falha a compilação
- Estes são apenas padrões: após instalado, `server` e `server_fp` em `config.toml` os sobrescrevem (veja [Arquivo de configuração](usage.pt-BR.md#arquivo-de-configuração)). Um `server_fp` inválido lá recusa todas as conexões em vez de desligar a verificação

> [!NOTE]
> Quando `AIRHAND_SERVER_FP` está vazio, o cliente memoriza o certificado do servidor na primeira conexão (`[server_trust]` no `config.toml`) e recusa outro diferente depois (confiança no primeiro uso; o console exibe "Confiar no primeiro uso" no canto superior esquerdo). Apenas aquela primeira conexão fica desprotegida contra um intermediário (MITM), então fixe a impressão digital em builds de produção. Se o certificado do servidor mudar de propósito, remova `[server_trust]` do `config.toml`.

### Compilar

Windows (PowerShell):

```powershell
cd client
npm install
$env:AIRHAND_SERVER    = "relay.example.com:4433"
$env:AIRHAND_SERVER_FP = "<impressão digital do certificado do servidor>"
npm run tauri build
```

macOS / Linux:

```bash
cd client
npm install
export AIRHAND_SERVER=relay.example.com:4433
export AIRHAND_SERVER_FP=<impressão digital do certificado do servidor>
npm run tauri build
```

A saída fica em `client/src-tauri/target/release/`:

| Sistema | Arquivos |
|---|---|
| Windows | `bundle/nsis/Airhand_<versão>_x64-setup.exe`: o instalador |
| macOS | `bundle/macos/Airhand.app` (~8 MB), `bundle/dmg/Airhand_<versão>_<arq>.dmg` |
| Linux | `airhand` (arquivo único, ~10 MB), `bundle/deb/Airhand_<versão>_amd64.deb` (puxa as dependências de bandeja, áudio e GStreamer) |

### Notas sobre Windows

- O instalador instala para todos os usuários e registra o serviço do sistema (veja [Instalação no Windows](usage.pt-BR.md#instalação-no-windows)); suas etapas extras ficam em `client/src-tauri/windows/hooks.nsh`
- `npm run tauri build -- --no-bundle` compila apenas `airhand.exe`, mas um build de lançamento recusa rodar sem estar instalado
- O runtime C é linkado estaticamente, portanto o redistribuível VC++ não é necessário
- Media Foundation é carregada sob demanda (delay-loaded), então edições Windows N (sem o Media Feature Pack) ainda rodam usando codificação por software

### Notas sobre macOS

- Para gerar apenas o `.app`, use `npm run tauri build -- --bundles app`; ele é compilado para a arquitetura da própria máquina (arm64 no Apple Silicon)
- O app é assinado apenas ad-hoc, não notarizado: na primeira vez em que abrir uma cópia em outro Mac, clique com o botão direito no Finder → Abrir (ou execute `xattr -dr com.apple.quarantine Airhand.app`)
- O macOS memoriza as permissões concedidas pela assinatura de código, e uma assinatura ad-hoc muda a cada compilação: após recompilar, remova o Airhand em Ajustes do Sistema → Privacidade e Segurança e conceda as permissões novamente. Para uso contínuo, coloque seu próprio Developer ID em `signingIdentity` em `client/src-tauri/tauri.macos.conf.json`

## Android (APK)

Requisitos: JDK 17 ou posterior (o incluído no Android Studio serve), Android SDK (plataforma 35) e NDK 27, targets Android do Rust e [cargo-ndk](https://github.com/bbqsrc/cargo-ndk):

```bash
# sdkmanager do Android SDK (ou marque-os no SDK Manager do Android Studio)
sdkmanager "platforms;android-35" "build-tools;35.0.0" "ndk;27.2.12479018"
rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
cargo install cargo-ndk
```

Depois compile em `android/` (o Gradle compila primeiro o núcleo Rust em `android/native` com cargo-ndk). Assim como no desktop, o endereço do servidor e a impressão digital são padrões embutidos que podem ser alterados depois nas Configurações do app.

Windows (PowerShell):

```powershell
cd android
# informe ao Gradle onde está o Android SDK (ou defina ANDROID_HOME)
"sdk.dir=C:/Users/<você>/AppData/Local/Android/Sdk" | Out-File -Encoding ascii local.properties
$env:AIRHAND_SERVER    = "relay.example.com:4433"
$env:AIRHAND_SERVER_FP = "<impressão digital do certificado do servidor>"
./gradlew assembleRelease
```

macOS / Linux:

```bash
cd android
export ANDROID_HOME=~/Library/Android/sdk   # geralmente ~/Android/Sdk no Linux
export AIRHAND_SERVER=relay.example.com:4433
export AIRHAND_SERVER_FP=<impressão digital do certificado do servidor>
./gradlew assembleRelease
```

Isso gera `android/app/build/outputs/apk/release/Airhand-<versão>-release.apk` (~12 MB, arm64-v8a / armeabi-v7a / x86_64).

- Um APK para celulares e TVs (Android 7.0 ou posterior); `-Pairhand.abis=arm64-v8a` compila apenas um tipo de CPU, mais rápido e menor
- **Assinatura**: com `AIRHAND_KEYSTORE` (mais `AIRHAND_KEYSTORE_PASSWORD`, `AIRHAND_KEY_ALIAS`, `AIRHAND_KEY_PASSWORD`) definido, o APK é assinado com sua chave; caso contrário, com a chave de depuração desta máquina, que ainda instala normalmente. Para APKs distribuídos e atualizados ao longo do tempo, use sempre a mesma chave própria
- `./gradlew assembleDebug` gera uma versão debug (pacote `app.airhand.android.debug`, instalável ao lado da release)
- Uma impressão digital malformada falha a compilação (mesma regra do desktop)
