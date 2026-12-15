# Android (celulares / tablets / TVs)

[← Voltar para o README](../README.pt-BR.md) · [English](android.md) · [简体中文](android.zh-CN.md)

Um único APK (`android/`, veja [Compilação](building.pt-BR.md#android-apk)) para celulares, tablets e TVs. O mesmo aplicativo exibe uma interface diferente dependendo de como é aberto:

| Aberto a partir de | Interface | O que faz |
|---|---|---|
| Tela inicial de celular / tablet | Interface de celular (três abas) | **Controlar outros**: visualizar e operar computadores ou outros celulares<br>**Ser controlado**: compartilhar a tela deste celular para outros visualizarem e operarem |
| Tela inicial de TV (Android TV / Google TV / TV boxes) | Interface de TV, tudo funciona com o controle remoto | **Somente visualização** (computadores ou celulares); sem controle, não pode ser controlado |

Em uma TV, o ponto de entrada de celular também alterna para a interface de TV.

## Celular: Remoto

- A página inicial é um **campo de código de controle de 6 dígitos**; conecta assim que os 6 dígitos são preenchidos ("Colar código" também encontra um código dentro de um texto como "código: 123 456"). A conexão acontece ali mesmo (um spinner no botão) e a tela remota abre ao conectar; código errado, dispositivo offline, muitas tentativas e afins são explicados logo abaixo do campo
- **Código de pareamento**: na primeira vez que você conecta a um computador, ele pede o código de pareamento de 6 dígitos do menu da bandeja dele (um diálogo aparece; em TVs, o teclado numérico alterna para o código de pareamento). Depois de pareado, ele memoriza este celular. Se a identidade de um computador mudar desde a última conexão (reinstalado, ou alguém tentando se passar por ele), será necessário digitar o código de pareamento atual para parear novamente. As sessões são criptografadas de ponta a ponta: o servidor de retransmissão não vê a tela nem o que você digita
- **Meus dispositivos**: cada dispositivo conectado é salvo (nome, sistema, código de controle, última conexão, token de retomada, chave pública ponta a ponta), então na próxima vez basta **um toque**. Se estiver offline, a linha diz "Offline · conecta automaticamente quando voltar" e a tela remota abre sozinha quando ele ficar online; você pode cancelar a qualquer momento. Dispositivos podem ser renomeados, ter o código copiado ou serem removidos (com desfazer)
- Um cartão no topo leva de volta para uma sessão que ainda está em andamento

A tela remota é em tela cheia com apenas um **botão redondo arrastável** (ele encaixa na borda esquerda / direita) que abre o menu: teclado, atalhos, som, sincronia A/V, qualidade (mesmas predefinições do desktop, além de redimensionamento (baixa latência / texto nítido, apenas para computadores, veja o painel de qualidade no [guia de uso](usage.pt-BR.md)) e o formato de vídeo), área de transferência (enviar para a área de transferência remota / digitar texto), telas (com vários monitores), ajustar à tela, gestos, desconectar. O topo do menu mostra o nome do dispositivo, formato de vídeo, taxa de quadros, latência e taxa de bits. Girar o celular para paisagem preenche a tela.

Dois **modos de entrada por toque** (dois botões grandes no menu alternam a qualquer momento; Configurações define o padrão; o padrão "Automático" usa trackpad para computadores e toque para celulares). Os gestos são explicados na primeira vez que cada modo é usado:

| Gesto | Trackpad (computadores) | Toque (computadores) | Toque (celulares) |
|---|---|---|---|
| Deslizar um dedo | Move o ponteiro (preciso devagar, acelerado rápido) | Arrasta com o botão esquerdo | Cada dedo é repassado: toques, toques longos, deslizes, pinça para zoom e gestos multitoque acontecem no celular remoto |
| Toque | Clique; tocar duas vezes = clique duplo | Clique sob o dedo | 〃 |
| Toque longo | Clique direito | Clique direito sob o dedo | 〃 |
| Tocar, segurar e arrastar | Arrasta com o botão esquerdo (selecionar texto, mover janelas) | — | 〃 |
| Toque com dois dedos | Clique direito | Clique direito | 〃 |
| Arrastar com dois dedos | Rolar (natural, com inércia) | Rolar | 〃 |
| Pinça | Ampliar, a visualização segue o ponteiro | Ampliar / mover a visualização | 〃 |
| Toque com três dedos | Mostrar / ocultar teclado | Igual | 〃 (o teclado fica no menu) |

Quando o celular remoto roda Android 7 (sem gestos contínuos de vários dedos), apenas um dedo é repassado e a pinça amplia a visualização local.

Depois de fazer pinça para ampliar a visualização local, um instante após seus dedos pararem, o app pede ao lado remoto uma imagem mais nítida (com base no tamanho ampliado, arredondado para cima para 720p / 1080p / 1440p / 4K, no máximo a resolução nativa da tela remota, ou um pouco menos se o decodificador deste dispositivo não aguentar), e volta à resolução da configuração de qualidade quando você reduz o zoom. O limite de taxa de bits permanece o mesmo: conteúdo em movimento pode parecer um pouco mais suave, conteúdo estático fica nítido em poucos quadros.

- No modo trackpad o ponteiro é desenhado localmente (com o formato remoto), então se move sem atraso; no modo toque um círculo que desaparece mostra onde você tocou
- **Teclado**: a imagem encolhe para permanecer totalmente visível acima dele, e uma fileira de teclas extras fica no topo: Esc, Tab, Ctrl, Alt, Shift, Win (⌘ para Macs), setas, Home / End, PgUp / PgDn, Del, F1–F12. Modificadores são fixáveis: toque uma vez apenas para a próxima tecla, de novo para travar, de novo para soltar (toque Ctrl e digite c = Ctrl+C). Enquanto um IME compõe texto (pinyin etc.), o texto aparece acima das teclas extras e só é enviado após escolhido
- Ao controlar um celular, as teclas **Voltar / Início / Recentes** ficam abaixo da imagem (podem ser desativadas nas Configurações), e o menu de atalhos traz ações do sistema: notificações, configurações rápidas, captura de tela, bloquear tela, menu de energia, volume (conforme suportado pelo celular). Para computadores, o menu de atalhos lista atalhos do sistema remoto (Windows / macOS / Linux)
- Se o celular remoto estiver com "Perguntar antes de conectar" ativado, a página inicial mostra "Aguardando … aceitar…" (cancelável) e a tela remota abre assim que aceito; se recusado ou ignorado por 60 s, o motivo é mostrado
- Um mouse e teclado conectados mapeiam diretamente para o mouse e teclado remotos
- **Jogos**: quando o computador remoto oculta o cursor (girando a câmera em um jogo), deslizes no trackpad e arrastos no toque enviam o deslocamento em vez de uma posição, para que a câmera gire suavemente e não pare na borda da imagem; um mouse conectado é capturado (Android 8+). **Trava do mouse** no menu faz o mesmo o tempo todo, por ex. para Macs, que não conseguem informar cursor oculto
- Voltar pergunta primeiro "Desconectar?", para não acontecer por acidente. Quedas de rede reconectam automaticamente; se o dispositivo ficar offline ele avisa e reconecta quando voltar; se o outro lado desconectou você ou mudou o código, ele informa o motivo e não tenta de novo
- Em segundo plano a sessão continua, a 2 fps e sem som, e retoma imediatamente quando você volta
- **Sincronia A/V** vem desligada por padrão. Ative no menu da sessão ou nas Configurações; a escolha é salva. Enquanto o som toca, o vídeo segue o relógio real de saída do áudio, e o áudio espera se o vídeo ficar para trás. Útil para assistir vídeos, adicionando latência de controle. Desligar o som, ir para segundo plano e reconectar reiniciam as medições de relógio
- O som usa buffer de jitter adaptativo (mesma abordagem do console desktop): o atraso de cada pacote é medido pelo tempo de captura e o buffer cresce imediatamente para cobri-lo, e o maior atraso de aproximadamente o último minuto também é o piso para o qual encolhe, evitando que uma oscilação ocasional cause outro corte logo após o buffer diminuir. Pequenos ajustes de velocidade compensam o desvio de relógio. Atraso acumulado excessivo descarta áudio antigo; sons curtos de notificação ainda tocam

## Celular: Compartilhar tela (ser controlado)

Na aba "Compartilhar tela", toque em **Iniciar compartilhamento de tela**: o Airhand pede permissão de notificação e gravação de áudio (a gravação é usada apenas para compartilhar **o que o celular está reproduzindo**, nunca o microfone; a tela é compartilhada mesmo se você recusar), e depois o sistema pede confirmação para gravar a tela. Ao compartilhar:

- O **código de controle** é exibido em dígitos grandes, com copiar e compartilhar. Como na instalação Windows, ele é **fixo** (salvo no diretório de dados próprio do app, e o servidor o guarda para este celular) até você tocar em "Alterar código de controle"
- **Perguntar antes de conectar** (ligado por padrão, pode ser desligado nas Configurações): quando alguém digita o código deste celular, aparece uma notificação e esta aba mostra "… quer conectar", informando se poderá ver ou controlar, de qual IP, e o **código de segurança** (o outro dispositivo mostra o mesmo; se não, alguém está no meio); você **Permite** ou **Recusa**, e é recusado automaticamente após 60 s. Até lá, eles não veem nada e não podem fazer nada. No máximo 2 solicitações aguardam sua resposta por vez; outras são rejeitadas (podem tentar novamente depois). Um dispositivo permitido reconecta sem perguntar até o compartilhamento parar (é reconhecido pela chave pública do handshake ponta a ponta, que o servidor não pode falsificar); após "Desconectar todos" ou troca de código, precisa ser permitido novamente
- **Quem está assistindo** (nome, IP) é listado, com "Desconectar todos"; a notificação sempre mostra "Compartilhando · código de controle" e "Parar compartilhamento"
- A tela permanece ligada enquanto alguém está assistindo (nada pode ser capturado com ela desligada); sem ninguém assistindo, nada é capturado ou codificado
- Abaixo há uma **lista de permissões**, cada item com seu propósito, estado e um botão "Ativar":
  - **Controle remoto** (serviço de acessibilidade): necessário para tocar, deslizar e digitar; sem ele o outro lado só pode ver (e é avisado disso). A partir do Android 13, apps não instalados por uma loja precisam primeiro ser liberados em "Informações do app → ⋮ no canto superior direito → Permitir configurações restritas"; o guia explica e leva até lá
  - **Compartilhar som** (Android 10+, permissão de gravação de áudio)
  - **Notificações** (Android 13+)
  - **Executar em segundo plano** (ignorar otimização de bateria): impede que o sistema pare o compartilhamento quando bloqueado ou em segundo plano

A entrada remota é mapeada para o celular assim: pontos de toque e o botão esquerdo do mouse são dedos (toque, toque longo, arrastar, deslizar; vários ao mesmo tempo viram multitoque), a roda do mouse desliza; Voltar, Início, Recentes, notificações, captura de tela e afins são **ações de sistema** no protocolo, enviadas pelas teclas de navegação e menu de atalhos do controlador (o menu de atalhos do console desktop também as lista quando o lado remoto é um celular). Para quem está no computador, clique direito / Esc = Voltar, clique do meio / Win sozinho = Início, Alt+Tab = Recentes, Ctrl+C / V / X / A = copiar / colar / recortar / selecionar tudo; digitação vai direto para o campo de texto em foco (teclas físicas de consoles desktop são traduzidas com layout US).

## Celular: Configurações

Endereço do servidor e impressão digital do certificado (os padrões são compilados e podem ser alterados aqui; uma impressão digital malformada não pode ser salva; deixada vazia, o certificado do servidor é memorizado na primeira conexão e outro diferente é recusado depois, e salvar a impressão digital novamente o esquece), nome deste dispositivo (exibido aos outros, padrão é o nome do dispositivo no sistema), perguntar antes de conectar, alterar código de controle, qualidade padrão, redimensionamento, entrada por toque padrão, reproduzir som por padrão, sincronia A/V, teclas de navegação para celulares, cursor local ao arrastar janelas (ligado por padrão: o cursor do trackpad continua desenhado enquanto um host Windows desenha o dele na imagem), limpar dispositivos salvos, versão e versão do protocolo.

## TV

- Digite o código de controle à esquerda com as teclas numéricas do controle remoto ou o teclado na tela; dispositivos recentes ficam à direita (setas para escolher, OK para conectar); para remover um dispositivo, use o botão excluir ao lado dele, ou segure OK / pressione Menu nele (pede confirmação antes); Configurações (servidor, impressão digital, nome do dispositivo) fica no canto superior direito
- A imagem fica em tela cheia com som ligado. **OK / Menu** abre o menu lateral: som, sincronia A/V, telas, qualidade (cada pressão escolhe a próxima predefinição), redimensionamento (baixa latência / texto nítido, apenas para computadores), formato de vídeo (automático / cada formato suportado por ambos os lados, cada pressão escolhe o próximo), tamanho da imagem (ajustar / preencher, cortando bordas / esticar), informações da conexão, desconectar; redimensionamento, formato de vídeo e tamanho da imagem são lembrados para conexões futuras; **esquerda / direita** alternam a tela remota; **Voltar** fecha o menu e pergunta antes de desconectar
- TVs apenas assistem, então não há aviso quando o outro lado não concedeu permissão de controle remoto (serviço de acessibilidade do celular, permissão de Acessibilidade do Mac)

## Onde os dados ficam armazenados

Configurações (`settings.json`), dispositivos salvos (`devices.json`) e o código de controle deste celular com o segredo para recuperá-lo (`host.json`) são mantidos apenas no diretório privado do app (`/data/data/app.airhand.android/files/`), que outros apps não conseguem ler. Backup e transferência entre dispositivos são desativados no manifesto, e **desinstalar o app exclui tudo isso**. Logs vão apenas para o logcat.
