# Desenvolvimento

[← Voltar para o README](../README.pt-BR.md) · [English](development.md) · [简体中文](development.zh-CN.md)

## Testes

```bash
# raiz do repositório: protocolo + biblioteca link + servidor (builds debug verificam a ordem de todos os locks do servidor, veja server/src/broker/lock.rs)
cargo test
# o servidor usa apenas o módulo wire de airhand-link (feature padrão client desligada); o cargo test acima sempre compila com client, então confira separadamente
cargo test -p airhand-link --no-default-features

# crates/airhand-proto/fuzz/: o que o servidor analisa antes de qualquer autenticação (handshake de versão, mensagens de sinalização, cabeçalhos de sessão); requer nightly e cargo-fuzz
cargo +nightly fuzz run signal    # também hello, session_header

# web/: console web (protocolo WebSocket, senha, certificado HTTPS)
cargo test

# client/: UI (simulações de jitter buffer e sincronia A/V, conversão H.264, textos da UI)
npm test

# client/src-tauri/: Rust do cliente (codificadores incl. sondagem de hardware, empacotamento Opus, conversão de formato…)
cargo test --lib
# captura de loopback de áudio (precisa de dispositivo de saída de áudio; toca tom de teste de 1,5 s a -60 dBFS, quase inaudível)
cargo test --lib loopback_captures_tone -- --ignored --nocapture
# Windows: microfone do controlador no Steam Streaming Microphone (precisa dele neste computador), gravado de volta como tom de 1 kHz
cargo test --lib mic_reaches_steam_streaming_microphone -- --ignored --nocapture

# android/native/: núcleo Rust Android (roda neste computador: controle em trânsito, keyframes, distribuição de áudio, formato de comandos)
cargo test
# android/: gestos (trackpad / toque / multitoque / repasse), teclado, códigos de controle, textos (cada problem / notice / system action do Rust tem textos em inglês, chinês e português do Brasil)
./gradlew testDebugUnitTest -Pairhand.abis=x86_64
```

Testar o host Android não exige um segundo celular: `android/native` tem um controlador em nível de protocolo que conecta ao código do celular a partir de um computador, conta quadros / áudio e consegue tocar e digitar:

```bash
# android/native/ (um app no emulador alcança um servidor neste computador em 10.0.2.2:4433)
cargo run --example probe -- <código de controle do celular> 8 --tap 0.5,0.5 --text hello --audio
# multitoque e ações do sistema: pinça para fora, abrir configurações rápidas (com "Perguntar antes de conectar" ligado, permita no celular antes; a contagem começa aí)
cargo run --example probe -- <código de controle do celular> 6 --pinch --action QuickSettings
```

No macOS, os testes de captura de tela / áudio (`sck_capture`, `loopback_captures_tone`, vídeo e áudio no teste ponta a ponta) e o teste de injeção de entrada (`mac_move_to_center`) precisam das permissões Gravação de Tela e Áudio do Sistema e Acessibilidade para o terminal que os executa (Ajustes do Sistema → Privacidade e Segurança). Sem elas, `sck_capture`, `loopback_captures_tone` e `mac_move_to_center` pulam a si mesmos; o teste ponta a ponta verifica que o host reporta a permissão ausente (em vez de falha de captura) e então pula as verificações de vídeo e áudio (área de transferência, ping, desconexão e o restante continuam sendo verificados).

Ponta a ponta (um servidor real, um host real com captura e codificação de tela e um controlador em nível de protocolo):

```bash
# raiz do repositório: iniciar um servidor sem fixação de certificado
cargo build -p airhand-server
AIRHAND_CERT=target/e2e/cert.pem AIRHAND_KEY=target/e2e/key.pem ./target/debug/airhand-server &

# client/src-tauri/
cargo test --lib e2e_roundtrip -- --ignored --nocapture   # vídeo / troca de codec / área de transferência / áudio / ping / desconexão
cargo test --lib e2e_reconnect -- --ignored --nocapture   # recuperar código após reiniciar servidor, trocar código
cargo test --lib e2e_mic -- --ignored --nocapture         # Windows: microfone do controlador pela retransmissão até Steam Streaming Microphone
```

## Ferramentas de depuração

```bash
# client/: build debug que inicia direto no modo controlador; AIRHAND_LOG define o nível de log
AIRHAND_DEV_CONTROLLER=1 AIRHAND_LOG=debug npm run tauri dev
# client/: medição de sincronia A/V (o host toca flash branco + bipe curto; uso no topo do script)
node scripts/measure-avsync.mjs <código-de-controle> [código-de-pareamento]

# client/src-tauri/: host headless, para testar o controlador na mesma máquina
# (silencie o controlador, senão o áudio reproduzido é capturado de novo e gera eco)
cargo run --release --example headless_host
# client/src-tauri/: benchmark de codificador (captura a tela real e compara codificadores)
cargo run --release --example encode_bench
```

Use builds release ao avaliar fluidez ou sincronia A/V: o redimensionamento na CPU é muito lento em builds debug (usado para "Texto nítido" ou quando a GPU não consegue redimensionar; 4K → 1080p leva cerca de 0,5 s por quadro). Para comparar GPU zero-copy e CPU: `cargo run --release --example encode_bench`.

## Depurando o serviço Windows

Builds debug rodam o host dentro do processo da bandeja, então `npm run tauri dev` não exige instalação. Para trabalhar no serviço em si, instale o instalador ou registre um build diretamente de um terminal como administrador:

```powershell
# client/src-tauri/
target\release\airhand.exe --install       # registra e inicia o serviço para este airhand.exe (cria config.toml ao lado)
target\release\airhand.exe --stop-service  # para antes de recompilar: o exe está em uso
target\release\airhand.exe --uninstall     # remove o serviço e a entrada de inicialização
```

O serviço e o host logam com `OutputDebugString`: execute o Sysinternals DebugView como administrador e habilite Capture → Capture Global Win32. Para outro nível de log, adicione `AIRHAND_LOG=debug` ao valor multistring `Environment` em `HKLM\SYSTEM\CurrentControlSet\Services\Airhand` e reinicie o serviço. Enquanto o serviço estiver instalado, um build debug iniciado de outro lugar ainda roda seu próprio host em processo (com seu próprio `config.toml` e código de controle).

## Console web

```bash
# compile a UI, depois inicie o serviço em web/ (conecta a um servidor em 127.0.0.1:4433, serve ../client/dist); abra http://localhost:8080
(cd client && npm run build)
cd web && cargo run
# ao trabalhar na UI: npm run dev em client/ e abra http://localhost:1420 (/ws é encaminhado ao airhand-web na porta 8080)
```

O protocolo WebSocket entre o console e o serviço controlador (o mesmo para console desktop e navegador) está descrito no topo de `crates/airhand-link/src/console.rs`.

## Linux / WSL

`bash client/scripts/linux-test.sh` executa todos os testes acima (unitários, captura e injeção de entrada X11, loopback de áudio, ponta a ponta, frontend). Os testes X11 abrem janelas em tela cheia e injetam entrada, então o script inicia seu próprio display Xvfb e deixa sua área de trabalho intacta; testes de áudio são pulados sem PulseAudio / PipeWire. Requer `sudo apt install xvfb x11-apps`.

No Windows você pode usar o WSL2 (testado no Ubuntu 24.04; o WSLg já vem com PulseAudio):

```bash
# Copie o repositório primeiro para o disco próprio do WSL (compilar sob /mnt/c ou /mnt/d é bem mais lento)
rsync -a --exclude target --exclude node_modules /mnt/<unidade>/<caminho>/airhand/ ~/airhand/
cd ~/airhand && bash client/scripts/linux-test.sh
```

- O console funciona no WSLg: `AIRHAND_DEV_CONTROLLER=1 npm run tauri dev` abre no desktop Windows
- Para rodar um host: `Xvfb :99 &`, depois `DISPLAY=:99 cargo run --example headless_host` (o próprio desktop do WSLg é Wayland)
- O WSL2 usa rede NAT por padrão: programas Windows alcançam um servidor dentro do WSL pelo IP do WSL (`ip addr show eth0`), ex.: `AIRHAND_SERVER=172.30.x.x:4433`

## Convenções

### Versões do protocolo

Existem dois números de versão (`crates/airhand-proto/src/lib.rs`); as regras estão em [Como funciona → Evolução do protocolo](architecture.pt-BR.md#evolução-do-protocolo):

- `SIGNAL_VERSION` / `SIGNAL_MIN`: cliente ⇄ servidor (sinalização, cabeçalho de sessão, ID de sessão do datagrama). O servidor aceita clientes dentro de seu intervalo; sem versão comum responde `Incompatible` (com seu próprio intervalo) e o cliente avisa ao usuário se deve atualizar o Airhand ou o servidor, tentando depois uma vez por minuto
- `SESSION_VERSION` / `SESSION_MIN`: host ⇄ controlador, negociada no handshake ponta a ponta; o servidor nunca a olha. Sem versão comum o controlador mostra `peerIncompatible`

Antes de alterar o protocolo, busque uma forma compatível; se houver, não suba a versão:

- Nova mensagem: adicione uma variante ao enum com um **número novo**; versões antigas a ignoram. Se o par puder não conhecê-la, adicione um bit de capacidade em `features` e só envie quando o par anunciar o bit
- Novo campo: apenas campos `Option` (ou `#[cbor(default)]`), com um número novo; campos obrigatórios devem ficar para sempre
- Novos valores de enum: enums que são apenas um número são declarados com `open_enum!` (`crate::cbor`), então um valor desconhecido decodifica como `Unknown(n)` onde aparecer; decida o que o receptor faz com ele (ignorar, usar padrão, tratar como "o par é mais novo")
- Novas variantes de enums com campos: só podem ser ignoradas como uma mensagem inteira, em um campo `Option` marcado com `crate::cbor::opt`, ou como elemento de lista marcado com `crate::cbor::open_vec`. Em qualquer outro lugar uma variante desconhecida é erro de decodificação, de propósito. Nunca coloque um enum com campos dentro de um `Option<…>` derivado simples (nem dentro de uma struct que fique em um `Option`): o derive do minicbor trata qualquer variante desconhecida lá dentro como `None` e pula a partir da posição errada (veja as notas em `cbor.rs`)
- Números não podem ser alterados ou reutilizados após lançados; suba a versão apenas quando não houver outro jeito (ex.: remover campo obrigatório)

O intervalo de versões no handshake de versão (chaves 0 e 1 dos mapas CBOR `ClientHello` / `ServerHello`, `signal::Versions`) e o ALPN **nunca** devem mudar, senão versões diferentes nem sequer conseguem dizer uma à outra que diferem. O teste `version_handshake_is_frozen` protege isso. Os testes de `airhand-proto` incluem exemplos de um par mais novo enviando mensagens, campos e valores de enum novos; escreva um semelhante ao adicionar uma regra de compatibilidade.

### Um protocolo, três implementações

`crates/airhand-proto/tests/v9.rs` guarda os bytes CBOR da v9. Uma vez lançada a v9 eles são fixos e não devem ser regenerados a partir da implementação: números de mensagens e posições de campos existentes continuam compatíveis, e novas mensagens ganham fixtures separados. Testes do receptor de cursor cobrem a ordenação entre ambas as faixas, e um teste de servidor usa QUIC real e a sessão do controlador para verificar que formatos de vídeo desconhecidos são confirmados e os quadros seguintes continuam chegando.

O lado Rust, o console (TypeScript) e o Android (Kotlin) falam todos os mesmos formatos: pacotes de mídia (`crates/airhand-proto/src/media.rs`), eventos de entrada, comandos de UI e opções de conexão (`airhand_link::controller::Command`, `ConnectOptions`). Todo o JSON entre as UIs e o Rust é camelCase: nomes de campo, valores de enum (`"h264"`, `"android"`, `"quickSettings"`) e um campo nomeando a variante de uniões marcadas (`cmd` para comandos, `type` para eventos e entrada, `kind` para problemas e avisos). `crates/airhand-link/tests/protocol.json` guarda amostras de cada, geradas por um teste Rust; `npm test` (`tests/protocol.test.ts`) e `./gradlew testDebugUnitTest` (`ProtocolTest`) verificam seus parsers e construtores contra o mesmo arquivo. Após mudar um formato, regenere-o com `AIRHAND_UPDATE_FIXTURES=1 cargo test -p airhand-link --test protocol` e faça os outros dois passarem.

`client/tests/protocol-contract.ts` contém literais gerados pelo mesmo teste Rust. `satisfies` checa cada campo contra os tipos TypeScript reais, e `npm test` roda `tsc` primeiro. Uma anotação de tipo sobre `JSON.parse()` não pode substituir essa verificação porque seu resultado `any` contorna a validação.

### Mensagens são tipos, não texto

Qualquer coisa que o usuário possa ver que cruza a rede ou vem do lado Rust é um enum (`ConnectError`, `Notice`, `ByeReason`, `Problem`…). A UI transforma isso em texto no idioma do usuário:

- Os textos do console ficam em `client/src/locales/zh.ts` (lista completa de chaves), `en.ts` e `pt.ts`
- Os textos da bandeja usam `tr!` em `client/src-tauri/src/tray.rs`
- `npm test` falha se alguma variante Rust de `Problem` / `NoticeView` não tiver texto em qualquer um dos idiomas
- Os textos do Android ficam em `android/app/src/main/res/values/strings.xml` (inglês, padrão), `values-zh/strings.xml` e `values-pt/strings.xml`; `Messages.kt` mapeia os tipos para eles. `./gradlew testDebugUnitTest` (`MessagesTest`) falha se algum `Problem` / `NoticeView` do Rust não tiver texto no Android, um texto com `detail` não o exibir, ou os idiomas divergirem em chaves ou placeholders
- Logs e erros internos são sempre em inglês

### Ícone

A fonte é `assets/icon.svg`. Após editá-la, execute `npx tauri icon ../assets/icon.svg -o src-tauri/icons` em `client/`, depois copie `src-tauri/icons/32x32.png` para `src-tauri/icons/tray.png`.
