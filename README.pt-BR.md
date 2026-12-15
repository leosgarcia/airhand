<p align="center"><img src="assets/icon.svg" width="96" alt="Airhand"></p>

<h1 align="center">Airhand</h1>

<p align="center"><b>Área de trabalho remota de alto desempenho e baixa latência</b><br>Transporte QUIC · codificação e decodificação por hardware · até 120 fps<br>Windows · macOS · Linux · Android · navegador</p>

<p align="center"><a href="README.md">English</a> · <b>Português (Brasil)</b> · <a href="README.zh-CN.md">简体中文</a></p>

---

Airhand é uma área de trabalho remota de **alto desempenho e baixa latência**: a tela é codificada na GPU (AV1 / HEVC / H.264) a até 120 fps e enviada via QUIC; quando a rede fica lenta, ele salta para o quadro mais recente em vez de acumular atraso; e o ponteiro do mouse é desenhado localmente, movendo-se sem atraso.

O mesmo programa é tanto o **host** (o dispositivo sendo controlado) quanto o **controlador** (o dispositivo a partir do qual você controla). Os dois lados se encontram por meio de um **servidor de retransmissão** implantado por você mesmo. Ele é pequeno e o Docker Compose o implanta com um único comando. Digite o **código de controle** de 6 dígitos do outro lado para conectar.

> [!NOTE]
> **Em desenvolvimento (0.2.3).** A partir do protocolo v9, cliente ⇄ servidor e host ⇄ controlador suportam cada um um intervalo de versões, novos recursos são negociados com bits de capacidade e mensagens desconhecidas são ignoradas, permitindo misturar versões posteriores; versões anteriores à v9 são incompatíveis, o que é detectado e informado (veja [Versões do protocolo](docs/development.pt-BR.md#versões-do-protocolo)).

## Desempenho

Cada etapa, da captura à exibição, foi construída para baixa latência:

- **Codificação e decodificação por hardware**: o host codifica na GPU (NVENC / Quick Sync / AMF, VideoToolbox, MediaCodec) em modo de baixa latência sem quadros B; o controlador decodifica na GPU (WebCodecs / MediaCodec). Medido com uma tela 4K transmitida em 1080p, a codificação AV1 por hardware leva cerca de 7 ms por quadro (placa gráfica RTX)
- **O melhor formato**: AV1 > HEVC > H.264, escolhendo automaticamente o formato mais eficiente suportado por ambos os lados; redimensionamento e conversão de cores usam SIMD e todos os buffers são reutilizados
- **Sem acúmulo de atraso**: o host limita os bytes em trânsito (≈ taxa de bits × (RTT + 50 ms)) e salta para o quadro mais recente em redes lentas; a taxa de bits acompanha o atraso de fila e a largura de banda medidos a cada confirmação, reduzindo em poucas centenas de milissegundos e recuperando gradualmente
- **Caminho direto**: além da retransmissão, as duas pontas abrem um caminho direto através de seus NATs (na mesma rede local, ou sempre que o NAT não for simétrico), fazendo vídeo e áudio deixarem de passar pelo servidor; o caminho de menor latência é escolhido automaticamente e, se o caminho direto cair, a sessão volta à retransmissão sem desconectar
- **QUIC + BBR**: o controle de congestionamento BBR é mais estável que o Cubic em redes com perda de pacotes, como Wi-Fi ou links de longa distância; mensagens de controle, áudio e vídeo têm filas separadas, então comandos do mouse e pings nunca esperam atrás de um quadro grande; o servidor de retransmissão apenas encaminha bytes e nunca analisa o vídeo
- **Decodificar e exibir**: o decodificador roda em modo de baixa latência e cada quadro é desenhado em um canvas dessincronizado assim que é decodificado, sem esperar pelo vsync
- **Ponteiro local**: o formato do cursor remoto é espelhado localmente e o movimento acontece no próprio dispositivo
- **Baixo uso de banda**: nenhum quadro é enviado enquanto a tela está parada, então uma área de trabalho ociosa quase não consome rede; sessões que não estão visíveis na tela caem para 5 fps

Veja [Como funciona → Vídeo](docs/architecture.pt-BR.md#vídeo) para detalhes.

## Recursos

- **Serviço do sistema Windows**: a tela de bloqueio, a tela de login e os prompts do UAC podem ser vistos e controlados, e o computador pode ser acessado após a inicialização, antes mesmo de alguém fazer login
- **Códigos de controle fixos**: sobrevivem a reinicializações, atualizações e até reinicializações do servidor, até você alterá-los manualmente
- **Console**: abas estilo navegador para controlar vários computadores ao mesmo tempo, além de uma visão multitela para acompanhar todos. Computadores conectados ficam salvos e reconectam com um clique; se algum estiver offline, conecta assim que voltar
- **Console web**: o controlador também pode rodar em Docker e ser usado pelo navegador, sem precisar instalar nada no computador de onde você controla
- **Android**: controle computadores e celulares a partir de um telefone usando trackpad ou toque, ou compartilhe sua própria tela para receber ajuda (você aprova cada conexão por padrão); assista na TV com o controle remoto
- **Áudio**: o som do sistema do host toca no controlador (Opus + buffer de jitter adaptativo), com sincronia A/V opcional para assistir vídeos. No sentido inverso, o microfone do controlador pode ir para um microfone virtual em hosts Windows (Steam Streaming Microphone, disponível após usar o Steam Remote Play uma vez) para reuniões e digitação por voz lá
- **Ferramentas práticas**: sincronização bidirecional da área de transferência, digitação da área de transferência como teclas, atalhos do sistema (Win, Alt+Tab, Ctrl+Shift+Esc…), múltiplos monitores, travamento de teclado em tela cheia, predefinições de qualidade
- **Seguro por padrão**: as sessões são criptografadas de ponta a ponta, então o servidor de retransmissão não vê a tela nem as teclas digitadas; a primeira conexão exige o código de pareamento da bandeja do outro computador (que nunca passa pelo servidor), passando a reconhecer sua identidade depois; TLS 1.3 com fixação de certificado (pinning), proteção contra força bruta nos códigos de controle; o host sempre vê quem está conectado e pode desconectar com um clique
- **Sem deixar rastros**: o host é apenas um ícone na bandeja e não inicia um WebView; tudo o que vale guardar fica em um único `config.toml`, outros arquivos temporários são apagados ao sair e nada permanece após a [desinstalação](docs/usage.pt-BR.md#desinstalação) (o Windows tem desinstalador, o macOS tem "Desinstalar Airhand…" no menu, e no Linux são dois comandos)
- **Inglês, Português (Brasil) e Chinês**: acompanha o idioma do sistema; avisos do outro computador e do servidor também aparecem no **seu** idioma

## Plataformas

| Plataforma | Host | Controlador | Observações |
|---|:-:|:-:|---|
| Windows 10 / 11 | ✅ | ✅ | Instalado; o host roda como serviço do sistema |
| macOS 13+ | ✅ | ✅ | O host precisa das permissões Gravação de Tela e Áudio do Sistema e Acessibilidade |
| Linux | ✅ | ✅ | O host suporta apenas desktops X11, com codificação por software por enquanto |
| Android 7+ celulares / tablets | ✅ | ✅ | Só pode ser visualizado enquanto o serviço de acessibilidade estiver desligado; o controlador conecta a um dispositivo por vez |
| Android TV / Google TV | — | Somente visualização | Operado inteiramente pelo controle remoto |
| Navegador (console web) | — | ✅ | Chrome / Edge, Safari 16.4+, Firefox 130+ |

Veja [Limitações conhecidas](docs/limitations.pt-BR.md) para ressalvas específicas de cada plataforma.

## Como funciona

```mermaid
flowchart LR
    host["Host<br>Windows / macOS / Linux / Android"]
    relay["Servidor de retransmissão<br>airhand-server (Docker)"]
    ctrl["Controlador<br>console desktop / console web / Android"]
    host <-->|"QUIC · UDP 4433"| relay
    relay <-->|"QUIC · UDP 4433"| ctrl
    host -. "direta (quando possível)" .- ctrl
```

O host se conecta ao servidor de retransmissão e recebe um código de controle de 6 dígitos; o controlador usa esse código para encontrá-lo. O servidor apenas registra códigos, pareia sessões e encaminha bytes; as sessões são criptografadas de ponta a ponta, portanto ele não vê o conteúdo. Tanto o host quanto o controlador conectam-se de saída ao servidor, então nenhum dos dois precisa de porta aberta ou IP público. Assim que uma sessão começa, as duas pontas também tentam abrir um caminho direto; quando funciona, o vídeo deixa de passar pelo servidor (caso contrário, permanece na retransmissão). Veja [Como funciona](docs/architecture.pt-BR.md) para detalhes.

## Início rápido

Você precisa de:

- Uma máquina acessível por ambos os lados, com Docker e a porta **UDP 4433** aberta
- Rust, Node.js 20+ e CMake para compilar o cliente (requisitos por plataforma em [Compilação](docs/building.pt-BR.md#requisitos))

### 1. Implantar o servidor de retransmissão

```bash
git clone https://github.com/sqlpxc/airhand.git
cd airhand
docker compose up -d
docker compose logs airhand | grep fingerprint   # anote a impressão digital SHA-256 do certificado
```

O certificado e o banco de dados dos códigos de controle ficam em `data/`. **Guarde esse diretório**: com um certificado novo, clientes já compilados não conseguirão mais conectar. As configurações do servidor estão em [Implantação](docs/deploy.pt-BR.md#servidor-de-retransmissão).

### 2. Compilar o cliente

Compile embutindo o endereço do servidor e a impressão digital do passo 1.

Windows (PowerShell):

```powershell
cd client
npm install
$env:AIRHAND_SERVER    = "relay.example.com:4433"
$env:AIRHAND_SERVER_FP = "<impressão digital do passo 1>"
npm run tauri build
```

macOS / Linux:

```bash
cd client
npm install
export AIRHAND_SERVER=relay.example.com:4433
export AIRHAND_SERVER_FP=<impressão digital do passo 1>
npm run tauri build
```

Os pacotes ficam em `client/src-tauri/target/release/bundle/`:

| Sistema | Pacote |
|---|---|
| Windows | `nsis/Airhand_<versão>_x64-setup.exe` |
| macOS | `macos/Airhand.app`, `dmg/Airhand_<versão>_<arq>.dmg` |
| Linux | `deb/Airhand_<versão>_amd64.deb` |

O endereço do servidor e a impressão digital também podem ser alterados depois em [`config.toml`](docs/usage.pt-BR.md#arquivo-de-configuração). Para o APK do Android, veja [Compilação → Android](docs/building.pt-BR.md#android-apk).

### 3. Conectar

1. Instale o Airhand nos dois computadores (no Windows execute o instalador, que requer privilégios de administrador; no macOS conceda as permissões solicitadas na primeira vez)
2. No computador **a ser controlado**, clique com o botão direito no ícone da bandeja (no macOS, clique no ícone da barra de menus) para ver o **código de controle** de 6 dígitos
3. No **seu** computador, escolha **Abrir console** no menu da bandeja (**Alternar para controlador** no macOS / Linux) e digite o código. Na primeira vez que conectar àquele computador, digite também o **código de pareamento** de 6 dígitos do menu da bandeja dele; depois disso não será mais necessário

O guia completo está em [Guia de uso](docs/usage.pt-BR.md).

### Sem instalar cliente: o console web

Inicie o console web em qualquer máquina com Docker e use-o pelo navegador:

```bash
cd web
AIRHAND_SERVER=relay.example.com:4433 AIRHAND_SERVER_FP=<impressão digital> docker compose up -d
```

Abra `http://localhost:8080` nessa máquina, ou `https://<endereço dela>:8080` a partir de outros computadores. Para senha de acesso, certificado HTTPS e proxy reverso, veja [Implantação → Console web](docs/deploy.pt-BR.md#console-web-docker).

## Documentação

| Documento | Conteúdo |
|---|---|
| [Guia de uso](docs/usage.pt-BR.md) | Host, instalação no Windows, arquivo de configuração, desinstalação, console, qualidade, idioma |
| [Implantação](docs/deploy.pt-BR.md) | Configurações do servidor de retransmissão, console web, proxies reversos |
| [Android](docs/android.pt-BR.md) | Controle pelo celular, compartilhamento do celular, gestos, TVs |
| [Compilação](docs/building.pt-BR.md) | Requisitos e pacotes por plataforma, assinatura, APK |
| [Como funciona](docs/architecture.pt-BR.md) | Arquitetura, estrutura do código, serviço Windows, pipelines de vídeo e áudio, sincronia A/V, arquivos em disco |
| [Segurança](docs/security.pt-BR.md) | Criptografia e fixação de certificado, proteção contra força bruta, códigos de controle e tokens de retomada |
| [Limitações conhecidas](docs/limitations.pt-BR.md) | Problemas conhecidos por plataforma |
| [Desenvolvimento](docs/development.pt-BR.md) | Testes, ferramentas de depuração, convenções do projeto |

## Notas de segurança

- Tudo roda sobre TLS 1.3 (QUIC), e os clientes verificam o servidor pela impressão digital do certificado. Um cliente compilado sem impressão digital memoriza o certificado do servidor na primeira conexão e recusa qualquer outro depois, deixando apenas a primeira conexão desprotegida; fixe a impressão digital em builds de produção
- **Criptografia de ponta a ponta**: imagem, som, teclado, mouse e área de transferência são criptografados entre o host e o controlador, de modo que o servidor de retransmissão não pode lê-los nem alterá-los; ele sabe apenas quem conectou a quem, quando e quanto tráfego passou. O console web é onde a criptografia ponta a ponta termina, então a máquina que o executa consegue ver a imagem
- **Código de controle + código de pareamento**: o servidor conhece todos os códigos de controle, por isso a primeira conexão também exige o código de pareamento da bandeja do host (que nunca passa pelo servidor, e o pareamento é pausado após 5 códigos incorretos); depois o host memoriza aquele controlador. O host Windows roda como SYSTEM, então quem conseguir conectar controla o computador com privilégios de administrador; a bandeja do host sempre mostra quem está conectado e permite desconectar ou alterar o código de controle ou de pareamento

Veja [Segurança](docs/security.pt-BR.md) para detalhes.

## Contribuindo

| Diretório | Conteúdo |
|---|---|
| `crates/` | O protocolo (`airhand-proto`) e o link cliente-servidor (`airhand-link`) |
| `server/` | Servidor de retransmissão |
| `web/` | Serviço do console web |
| `client/` | Cliente desktop: Tauri (Rust) + interface React, também usada pelo console web |
| `android/` | Aplicativo Android (Kotlin + Jetpack Compose) e seu núcleo Rust |

Como rodar os testes, ferramentas de depuração e convenções do projeto (versões do protocolo, textos da UI…) estão em [Desenvolvimento](docs/development.pt-BR.md).

## Licença

[MIT](LICENSE)
