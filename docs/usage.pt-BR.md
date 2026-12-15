# Guia de uso

[← Voltar para o README](../README.pt-BR.md) · [English](usage.md) · [简体中文](usage.zh-CN.md)

## Host (padrão)

Dê um duplo clique para executar (no Windows instale primeiro, veja [Instalação no Windows](#instalação-no-windows)). Um ícone aparece na bandeja do sistema no canto inferior direito (no macOS na barra de menus no topo da tela, no Linux na barra superior / área de status). Cinza significa não conectado ao servidor, colorido significa conectado. O menu de clique direito (clique simples no macOS) contém:

- Modo atual e status do servidor
- O **código de controle** e "Copiar código de controle"
- O **código de pareamento**, "Copiar código de pareamento" e **Alterar código de pareamento**: um controlador que ainda não pareou com este computador precisa dele, além do código de controle, na primeira conexão (veja "Pareamento" abaixo)
- Quem está controlando este computador no momento (com o **código de segurança** após cada conexão) e **Desconectar todos os controladores**
- **Alterar código de controle**: o código antigo para de funcionar imediatamente e os controladores conectados são desconectados; o código de pareamento também muda e todos os controladores pareados são esquecidos
- **Esquecer controladores pareados**: eles precisarão do código de pareamento novamente
- Abrir console e **Iniciar com o Windows** (Windows) / Alternar para controlador (macOS, Linux) e **Abrir no início da sessão** (macOS) / Idioma / **Desinstalar Airhand…** (macOS, veja [Desinstalação](#desinstalação)) / Sair

Após uma queda de rede, o host reconecta automaticamente com backoff exponencial e **recupera seu código de controle antigo**, mesmo após uma reinicialização do servidor. O código é **fixo**: fica salvo no `config.toml`, e o servidor o reserva para este computador pelo tempo que permanecer offline (códigos sem uso por 180 dias são liberados), mantendo-se igual entre reinicializações e atualizações até que você o altere.

**Pareamento**: o servidor de retransmissão atribui os códigos de controle, portanto ele conhece todos eles; o código de controle sozinho, portanto, não permite acesso (senão o servidor poderia conectar por conta própria). Na primeira vez que um controlador conecta a este computador, precisa informar o **código de pareamento** de 6 dígitos do menu da bandeja; o código de pareamento nunca passa pelo servidor. Depois disso este computador memoriza o controlador e apenas o código de controle já basta. Após 5 códigos de pareamento errados seguidos, o pareamento é pausado (a bandeja avisa) até você gerar um novo código de pareamento. Se você não quiser códigos de pareamento (por ex., se usa apenas um servidor de retransmissão próprio de confiança), defina `access = "open"` no `config.toml`. Veja [Segurança → Criptografia de ponta a ponta](security.pt-BR.md#criptografia-de-ponta-a-ponta).

> No Linux, o ícone da bandeja usa AppIndicator. Funciona direto no Ubuntu, KDE, Xfce e similares; no GNOME padrão é necessária a extensão "AppIndicator and KStatusNotifierItem Support". Sem a biblioteca AppIndicator, o programa ainda funciona como host e imprime o código de controle no log (stderr).

> No macOS, o host precisa de duas permissões do sistema: **Gravação de Tela e Áudio do Sistema** (para capturar tela e som) e **Acessibilidade** (para controlar teclado e mouse). O macOS solicita na primeira execução; enquanto alguma faltar, o menu avisa, e clicar no item abre a página correspondente em Ajustes do Sistema → Privacidade e Segurança. Um controlador conectado também é informado de qual permissão está faltando (no próprio idioma do controlador), e a mensagem some assim que concedida. Após conceder Gravação de Tela e Áudio do Sistema, reabra o Airhand. O Airhand normalmente fica apenas na barra de menus e aparece no Dock enquanto o console está aberto.

> **Abrir no início da sessão** no macOS (alternado no menu do ícone da barra de menus): após fazer login, o Airhand inicia sozinho na barra de menus para que o Mac possa ser controlado após reiniciar (no macOS programas só podem iniciar após o login, e a tela de login não pode ser capturada de qualquer forma; com login automático equivale a iniciar no boot). É a mesma entrada que "Abrir ao Iniciar Sessão" em Ajustes do Sistema → Geral → Itens de Início ("Itens de Início e Extensões" em algumas versões do macOS), então desativar lá também funciona e o menu acompanha. **Ele é ativado na primeira vez que o Airhand é executado a partir da pasta Aplicativos** (o macOS mostra uma notificação de "Item de Início Adicionado"), e apenas nessa vez: se você desativar, permanece desativado e o Airhand nunca volta a ativá-lo sozinho. Apenas um Airhand na pasta Aplicativos (`/Applications` ou `~/Applications`) pode ativar isso: quando aberto diretamente de Downloads ou de uma imagem de disco, o macOS o executa em um local temporário que não existirá na próxima vez, então o menu pede que você o mova para a pasta Aplicativos primeiro.

## Instalação no Windows

No Windows, o Airhand é instalado com seu instalador (em `C:\Program Files\Airhand` para todos os usuários; requer privilégios de administrador). O host roda como o serviço do sistema **Airhand**, como SYSTEM na sessão de quem estiver na tela, continuando a funcionar na tela de bloqueio, na tela de login e nos prompts do UAC, acompanhando trocas de usuário. O ícone da bandeja é um programa comum que exibe o status do serviço e o controla:

- Abrir o Airhand inicia o serviço; **Sair** na bandeja o interrompe (como antes, o computador não pode ser controlado após sair); quando o serviço para (ou é desinstalado), os ícones da bandeja também fecham
- **Iniciar com o Windows** (menu da bandeja, ativado por padrão): o serviço inicia no boot, permitindo controlar o computador antes de qualquer login, e o ícone da bandeja aparece após entrar
- O arquivo de configuração `config.toml` fica no diretório de instalação (criado na instalação, veja [Arquivo de configuração](#arquivo-de-configuração)) e é mantido pelo serviço; edite-o como administrador
- **Desinstalar** (Configurações → Aplicativos) para e remove o serviço, a entrada de inicialização, `config.toml` e o programa; nada é deixado para trás (veja [Desinstalação](#desinstalação)). Instalar uma nova versão sobre uma antiga mantém o `config.toml`, preservando o código de controle e Meus dispositivos, mesmo se optar por desinstalar a versão antiga primeiro
- Um `airhand.exe` avulso não roda sem estar instalado: builds de lançamento pedem para executar o instalador. Builds de depuração (`npm run tauri dev`) rodam o host dentro do processo da bandeja, como no macOS e Linux, com `config.toml` ao lado do executável (`client/src-tauri/target/debug/`)

## Arquivo de configuração

Tudo o que o Airhand salva fica em um único `config.toml` (com comentários). O menu no canto superior esquerdo do console também mostra onde ele está:

| Sistema | Localização |
|---|---|
| Windows | O diretório de instalação: `C:\Program Files\Airhand\config.toml` (ao lado do programa para builds de depuração não instalados) |
| macOS | `~/Library/Application Support/app.airhand.client/config.toml` |
| Linux | `$XDG_CONFIG_HOME/airhand/config.toml`, por padrão `~/.config/airhand/config.toml` |

| Chave | Descrição |
|---|---|
| `server` | `host:porta` do servidor de retransmissão; sem ela, usa o endereço compilado no programa |
| `server_fp` | Impressão digital do certificado do servidor; `""` significa sem impressão digital fixa: o certificado do servidor é memorizado na primeira conexão (`[server_trust]`) e outro diferente é recusado depois; sem ela, usa a impressão digital embutida |
| `[server_trust]` | Escrito pelo Airhand: a impressão digital do certificado do servidor memorizada na primeira conexão (quando nenhuma impressão digital está definida). Remova-a se o servidor realmente receber um novo certificado |
| `access` | Se controladores não pareados podem conectar: `"pairing"` (padrão) exige o código de pareamento da bandeja; `"open"` permite qualquer um com o código de controle (o que significa confiar no servidor de retransmissão) |
| `autostart` | Windows: iniciar com o Windows (também no menu da bandeja). macOS: registro de Abrir no início da sessão; os Ajustes do Sistema prevalecem, então editar só esta linha não tem efeito. Sem ela, Abrir no início da sessão ainda não foi ativado por padrão (veja acima) |
| `[code]` | O código de controle deste computador e o segredo para recuperá-lo. Apague `code` e `secret` para obter um novo código |
| `[host]` | Mantido pelo Airhand: identidade de criptografia ponta a ponta deste computador como host (`key`), o código de pareamento e se o pareamento está pausado, tudo armazenado criptografado. Apagar `key` cria uma nova identidade: controladores conectados antes avisarão que a identidade deste computador mudou |
| `[[paired]]` | Mantido pelo Airhand: controladores pareados (chave pública, nome, quando parearam); conectam sem o código de pareamento. Apague uma entrada para esquecer aquele controlador |
| `[controller]` | Mantido pelo Airhand: a identidade de criptografia ponta a ponta do console (armazenada criptografada, uma por conta no Windows). Computadores pareados reconhecem o console por ela; apague-a e será preciso parear novamente |
| `[[device]]` | **Meus dispositivos** do console: computadores aos quais você se conectou (código de controle, nome deles, nome que você deu, últimas configurações de qualidade, última conexão, chave pública `host_key`). Salvo automaticamente ao conectar, até 50. Para adicionar manualmente, escreva os 6 dígitos em `code` |

- Reinicie o Airhand após alterar configurações (Sair e abrir novamente). O Airhand preserva suas edições e comentários ao salvar o código ou dispositivos
- **Apagado por acidente** (o arquivo ou o diretório inteiro): é recriado com as configurações padrão na inicialização e em poucos segundos durante a execução. O código de controle deste computador, a configuração de inicialização automática (no macOS, o registro de Abrir no início da sessão), as identidades ponta a ponta, os controladores pareados e Meus dispositivos são preservados de antes da exclusão, para nada se perder; outras configurações voltam ao padrão
- Um código de controle basta para controlar o computador, então trate-o como uma chave. No macOS / Linux apenas sua conta pode ler e gravar o arquivo (permissão 600, diretório 700). No Windows o arquivo fica no diretório de instalação, legível por todas as contas do computador: o segredo deste computador é criptografado com DPAPI para a conta SYSTEM, e os códigos em Meus dispositivos com a conta Windows que os salvou, de modo que outras contas e outros computadores não conseguem lê-los (cada conta no mesmo computador vê apenas seus próprios dispositivos)
- O Windows o remove ao desinstalar; no macOS / Linux ele permanece após remover o programa (como é costume nesses sistemas), então remova-o também, veja [Desinstalação](#desinstalação)

## Desinstalação

Após estes passos, nada do Airhand permanece no computador (exceto duas coisas no macOS que o sistema protege e o Airhand não pode remover, veja o final de [macOS](#macos)). O arquivo de configuração guarda o código de controle deste computador e os códigos dos computadores em Meus dispositivos (que funcionam como chaves), portanto apague-o se parar de usar o Airhand.

### Windows

Configurações → Aplicativos → Airhand → Desinstalar. O desinstalador para e remove o serviço do Airhand e a entrada de inicialização, além de excluir o diretório de instalação (incluindo `config.toml`), as chaves de registro gravadas pelo instalador, as regras do Firewall do Windows adicionadas para `airhand.exe` e os diretórios temporários do console. Nada mais a fazer manualmente.

(Escolher "desinstalar a versão antiga primeiro" durante uma atualização não é uma desinstalação completa: `config.toml` é mantido, veja [Instalação no Windows](#instalação-no-windows).)

### macOS

Aplicativos do macOS não possuem desinstalador, e mover o app para o Lixo remove apenas o programa em si. Além do programa, o Airhand deixa o seguinte no macOS (na ordem em que são removidos):

| Item | Onde | Observações |
|---|---|---|
| Abrir no início da sessão | Ajustes do Sistema → Geral → Itens de Início ("Itens de Início e Extensões" em algumas versões do macOS), em "Abrir ao Iniciar Sessão" e "Atividade em Segundo Plano" | Precisa ser cancelado pelo próprio Airhand: se você excluir o app primeiro, uma entrada inativa do Airhand fica nos dois lugares |
| Permissões | Ajustes do Sistema → Privacidade e Segurança: Gravação de Tela e Áudio do Sistema, Acessibilidade e assim por diante | Só podem ser limpas enquanto o app ainda está lá; depois de excluído o macOS não o encontra mais |
| Configuração | `~/Library/Application Support/app.airhand.client/` | Guarda os códigos de controle, então lembre-se de excluir |
| Caches criados pelo macOS | `*app.airhand.client` nos diretórios de cache e temporários do sistema (`getconf DARWIN_USER_CACHE_DIR`, `DARWIN_USER_TEMP_DIR`) | Criados pelo Metal e WebKit sob o nome do Airhand; na maioria vazios, no máximo um pequeno cache de shaders de GPU. Os do WebKit no diretório temporário não podem ser removidos, veja o final |
| Relatórios de falha | `~/Library/Logs/DiagnosticReports/airhand-*.ips`, `~/Library/Application Support/CrashReporter/airhand_*.plist` | Só existem se o Airhand tiver travado |
| Configurações do ícone na barra de menus | `~/Library/Preferences/app.airhand.client.plist` | O Airhand não usa este arquivo e normalmente ele não existe: o macOS o cria quando você arrasta com ⌘ o ícone da barra de menus (sua posição) ou o desliga em Ajustes do Sistema → Barra de Menus (oculto). Se permanecer, o ícone continuará oculto após reinstalar o Airhand |

**Desinstalando pelo menu**: clique no ícone do Airhand na barra de menus e escolha **Desinstalar Airhand…**. Após confirmar, ele remove tudo na tabela nessa ordem (pulando o que o sistema protege, veja o final), move o Airhand para o Lixo e encerra; esvazie o Lixo para apagar de vez. Se algum item falhar, a mensagem final o lista; finalize-o com o comando correspondente em "Desinstalando manualmente" abaixo.

**Desinstalando manualmente**: se o Airhand não abrir, ou se preferir fazer por conta própria. Os dois primeiros passos precisam vir antes de excluir o app, **nesta ordem**.

1. Clique no ícone do Airhand na barra de menus, **desative "Abrir no início da sessão"** e escolha **Sair** (versões antigas não têm esse item e nunca registraram um item de início, então apenas saia).
2. Abra o Terminal e limpe as permissões (apenas as do Airhand):

   ```bash
   tccutil reset All app.airhand.client
   ```

   Deve dizer `Successfully reset All approval status for app.airhand.client`. Se disser `No such bundle identifier`, o app já foi removido, veja "Já excluí o app" abaixo.
3. Exclua o restante e o programa:

   ```bash
   rm -rf ~/Library/Application\ Support/app.airhand.client
   find "$(getconf DARWIN_USER_CACHE_DIR)" "$(getconf DARWIN_USER_TEMP_DIR)" -maxdepth 1 -name '*app.airhand.client' -exec rm -rf {} + 2>/dev/null
   find ~/Library/Logs/DiagnosticReports ~/Library/Application\ Support/CrashReporter -maxdepth 1 -name 'airhand[-_]*' -delete 2>/dev/null
   defaults delete app.airhand.client 2>/dev/null; rm -f ~/Library/Preferences/app.airhand.client.plist
   rm -rf /Applications/Airhand.app ~/Applications/Airhand.app
   ```

   Uma linha por item: a configuração, os caches criados pelo macOS, os relatórios de falha, as configurações do ícone da barra de menus e o programa. Em vez da última linha você também pode arrastar o Airhand da pasta Aplicativos para o Lixo (e esvaziá-lo). O `find` encontra diretórios protegidos de outros apps; esses erros são silenciados e não afetam o resultado. As configurações do ícone da barra de menus são primeiro removidas via serviço de preferências do sistema (`defaults delete`), que deixa um arquivo vazio para o `rm` apagar.

**Verificação**: se estes comandos não imprimirem nada além dos diretórios vazios do WebKit no diretório temporário (que não podem ser removidos, veja o final), e nem Ajustes do Sistema → Geral → Itens de Início nem Privacidade e Segurança → Gravação de Tela e Áudio do Sistema / Acessibilidade listarem o Airhand, tudo foi removido.

```bash
ls -d ~/Library/Application\ Support/app.airhand.client ~/Library/Preferences/app.airhand.client.plist /Applications/Airhand.app ~/Applications/Airhand.app 2>/dev/null
find "$(getconf DARWIN_USER_CACHE_DIR)" "$(getconf DARWIN_USER_TEMP_DIR)" -maxdepth 1 -name '*app.airhand.client' 2>/dev/null
find ~/Library/Logs/DiagnosticReports ~/Library/Application\ Support/CrashReporter -maxdepth 1 -name 'airhand[-_]*' 2>/dev/null
```

**Já excluí o app** (sem fazer os passos 1 e 2 antes): coloque o Airhand.app de volta onde estava (por exemplo arraste-o do `.dmg` baixado para a pasta Aplicativos novamente), abra-o e comece de novo pelo passo 1. O macOS ainda lembra o item de início, e desativá-lo no menu remove ambas as entradas, em "Abrir ao Iniciar Sessão" e "Atividade em Segundo Plano". Se preferir não instalar de novo, remova manualmente: selecione o Airhand em "Abrir ao Iniciar Sessão" nos Itens de Início e clique em "−", faça o mesmo em Privacidade e Segurança → Gravação de Tela e Áudio do Sistema / Acessibilidade e depois execute o passo 3.

**O que o Airhand não consegue remover**: o sistema protege estes dois.

- Os diretórios do WebKit `com.apple.WebKit.*+app.airhand.client` no diretório temporário do sistema (só existem se você abriu o console): estão sob Proteção de Integridade do Sistema (SIP), então ninguém pode removê-los; tentar apagar retorna `Operation not permitted`, e a desinstalação pelo menu os ignora. Estão vazios; todo app que usa WebKit (incluindo o Safari) tem diretórios assim lá.
- No macOS 26 e posteriores, a lista de apps permitidos na barra de menus (Ajustes do Sistema → Barra de Menus → Permitir na Barra de Menus) ainda pode mostrar o Airhand. O sistema guarda essa lista em um arquivo protegido e não oferece forma de remover um único app dela; só é possível redefinir a lista inteira como descrito abaixo. É apenas um registro e não faz nada se você deixar como está; se instalar o Airhand novamente e o tiver desligado lá antes, o ícone não aparecerá na barra de menus até você ligá-lo de volta lá.

**Redefinindo a lista de apps da barra de menus** (opcional, macOS 26 e posteriores): a lista é a entrada `trackedApplications` em `~/Library/Group Containers/group.com.apple.controlcenter/Library/Preferences/group.com.apple.controlcenter.plist`. Depois de excluir essa entrada e encerrar e iniciar a sessão novamente, a lista fica vazia; apps com ícone na barra de menus são adicionados de novo conforme rodam, e apps excluídos não voltam. Isso não é algo fornecido pela Apple, edita o arquivo próprio do sistema e **limpa as escolhas de todos os apps da lista**: ícones de barra de menus que você desativou voltarão a aparecer e você terá que desativá-los novamente em Ajustes do Sistema → Barra de Menus.

1. Dê ao Terminal Acesso Total ao Disco: ative o Terminal em Ajustes do Sistema → Privacidade e Segurança → Acesso Total ao Disco (se não estiver listado, clique em "+" e adicione Aplicativos → Utilitários → Terminal), depois feche o Terminal e abra-o novamente. O arquivo fica em um diretório protegido e não pode ser lido ou alterado sem isso.
2. Feche os Ajustes do Sistema e, no Terminal, faça backup do arquivo e exclua a entrada:

   ```bash
   cd ~/Library/Group\ Containers/group.com.apple.controlcenter/Library/Preferences
   cp group.com.apple.controlcenter.plist ~/group.com.apple.controlcenter.plist.bak
   defaults delete "$PWD/group.com.apple.controlcenter.plist" trackedApplications
   ```

   Exclua com `defaults` em vez de editar o arquivo diretamente: o serviço de preferências do sistema ainda o mantém em cache e pode sobrescrever um arquivo editado com o conteúdo antigo.
3. Encerre a sessão e faça login novamente (ou reinicie), depois confira em Ajustes do Sistema → Barra de Menus.
4. Desative o Terminal novamente em Acesso Total ao Disco.

Para recuperar a lista antiga: em um Terminal com Acesso Total ao Disco, execute `defaults import ~/Library/Group\ Containers/group.com.apple.controlcenter/Library/Preferences/group.com.apple.controlcenter.plist ~/group.com.apple.controlcenter.plist.bak`, depois encerre a sessão e entre novamente.

### Linux

```bash
sudo apt remove airhand     # o programa (instalado a partir do .deb)
rm -rf ~/.config/airhand    # o arquivo de configuração: apt (mesmo purge) nunca toca em arquivos do seu diretório home
```

Não há entrada de inicialização nem permissões do sistema para limpar no Linux. Os diretórios temporários do ícone da bandeja e do console (`$XDG_RUNTIME_DIR/airhand-run-*`, `/tmp/airhand-webview-*`) são excluídos quando o Airhand encerra; só ficam para trás se o processo for morto à força (são limpos na próxima inicialização), e o sistema geralmente os limpa ao encerrar a sessão ou reiniciar. Para removê-los manualmente: `rm -rf "$XDG_RUNTIME_DIR"/airhand-run-* /tmp/airhand-webview-*`.

### Android

Desinstale o app no sistema: as configurações, dispositivos salvos e o código de controle deste celular ficam todos no diretório privado do app, que o sistema exclui (veja [Android → Onde os dados ficam armazenados](android.pt-BR.md#onde-os-dados-ficam-armazenados)); o serviço de acessibilidade usado para controle remoto vai junto com o app.

## Controlador

Bandeja → **Alternar para controlador** abre o console. Fechar a janela do console retorna ao modo host. No Windows o item é **Abrir console**: o host continua rodando no serviço enquanto o console está aberto.

- Funciona como um navegador: cada computador ganha uma **aba** que você pode arrastar para reordenar e fechar (= desconectar) com × ou clique do meio. Clique em **+** para uma nova conexão, digite o código de controle de 6 dígitos (colar `123 456` funciona) e, ao conectar, a aba se transforma no computador. Com duas ou mais conexões, uma aba **Visão multitela** aparece à esquerda
- **Primeira conexão a um computador**: quando ele pede um código de pareamento (hosts desktop pedem por padrão), a página de nova conexão mostra um campo "Código de pareamento": digite o código de pareamento de 6 dígitos do menu da bandeja dele e conecte novamente (ou cole todos os 12 dígitos de uma vez: código de controle + código de pareamento). Após pareado, ele memoriza este console
- **Criptografia de ponta a ponta**: as sessões são criptografadas de ponta a ponta, então o servidor de retransmissão não vê a tela nem as teclas. O console memoriza a identidade de um computador na primeira conexão; se a identidade mudar depois (reinstalado, ou alguém tentando se passar por ele), o console avisa e não reconecta sozinho. Depois de confirmar que foi reinstalado, digite o código de pareamento atual da bandeja dele para parear novamente. Passe o mouse sobre o código de controle na barra de ferramentas para ver o **código de segurança**: se a bandeja do computador remoto mostrar o mesmo, não há ninguém no meio
- **Meus dispositivos**: os computadores aos quais você se conecta ficam salvos (no `config.toml`); da próxima vez, um clique na página de nova conexão conecta com as últimas configurações de qualidade usadas. Renomeie ou remova-os (com desfazer), e busque quando houver muitos. Se algum estiver offline, não há erro: a aba abre e aguarda, conectando assim que voltar (usando o token de retomada salvo, o que não conta como tentativa de adivinhação de código)
- A janela não tem barra de título do sistema: arraste uma parte vazia da barra de abas para movê-la, dê duplo clique para maximizar. O ícone à esquerda (ou configurações à direita) abre o menu: nome deste computador, status do servidor, idioma, alternar para host. Fechar o console com conexões abertas (inclusive pela barra de tarefas ou Alt+F4) pede confirmação antes
- Atalhos (quando não estiver controlando um computador): Ctrl+T nova conexão, Ctrl+W fechar aba, Ctrl+Tab / Ctrl+Shift+Tab alternar abas, Ctrl+1–9, Ctrl+Shift+T reabrir última conexão fechada. Enquanto a tela remota tiver foco, todas as teclas vão para o computador remoto
- Barra de ferramentas (como uma barra de endereços): nome remoto, código de controle, taxa de quadros / taxa de bits / latência, codificador; troca de monitor, **Qualidade**, atalhos, área de transferência (sincronia bidirecional / digitar como teclas), som (mudo / sincronia A/V), microfone (apenas quando o computador remoto suporta, veja [Microfone](#microfone) abaixo), tamanho real (1:1), tela cheia, desconectar
- Em tela cheia, a barra de abas fica oculta e a barra de ferramentas desliza para dentro quando o mouse toca a borda superior; clique no nome remoto para alternar para outra conexão sem sair da tela cheia. O console também tenta travar o teclado para que atalhos do sistema como a tecla Win e Alt+Tab vão para o computador remoto. No macOS, a tela cheia não abre um Espaço separado e a barra de menus e o Dock ficam ocultos (para não cobrir a barra de ferramentas ou a barra de tarefas remota; eles voltam quando você vai para outro app); saia da tela cheia pelo botão da barra de ferramentas. O botão verde da janela entra na tela cheia nativa do sistema, com a barra de menus e o Dock normais
- **Girando a câmera em jogos**: quando o computador remoto oculta o cursor (segurando o botão direito para girar a câmera em World of Warcraft, jogos em primeira pessoa), o mouse muda para movimento relativo e o ponteiro local é travado na imagem para não parar na borda da tela. Ele é liberado quando o cursor remoto volta (se um botão do mouse estiver pressionado, apenas quando você soltá-lo: alguns jogos fazem o cursor piscar enquanto a câmera gira), ou com **Ctrl+Alt+Shift+M** ou segurando Esc (cerca de um segundo; em tela cheia o teclado fica travado, então um Esc rápido ainda vai para o computador remoto). Se o computador remoto for um Mac (ele não consegue detectar cursor oculto) ou o jogo não ocultar o cursor, trave o mouse manualmente pelo botão na barra de ferramentas ou **Ctrl+Alt+Shift+M**; libere da mesma forma, com Ctrl+Alt+Shift+M ou segurando Esc
- Quedas breves de rede reconectam automaticamente. Se o usuário no host desconectar você, o console avisa e não reconecta
- Se o computador remoto ficar offline (desligado, suspenso, sem rede), o console mostra "Aguardando o computador remoto voltar…" e reconecta assim que ele voltar com o código antigo. Ele não fica insistindo enquanto isso, e o servidor não confunde as reconexões com tentativa de adivinhar o código
- Ao conectar a um celular, o dono pode precisar aceitar primeiro (padrão no Android): o console mostra "Aguardando … aceitar…" e inicia assim que aceito; se recusado ou ignorado, o motivo é exibido e não tenta novamente. Em celulares, o menu de atalhos traz ações do sistema como Voltar, Início e Notificações

**Painel de qualidade**: predefinições de Economia (720p / 24 fps / 1,2 Mbps) passando por Equilibrado (1080p / 30 fps / 4 Mbps), Fluido (1080p / 60 fps / 8 Mbps) e HD (1440p / 60 fps / 16 Mbps) até Original (resolução nativa / 60 fps / 30 Mbps), ou defina manualmente o limite de resolução, taxa de quadros (15–120), limite de taxa de bits (0,5–50 Mbps), codec e taxa de bits adaptativa. O console oferece apenas codecs que este computador consegue decodificar por hardware; se o host não tiver codificador de hardware correspondente, ele recua automaticamente, e a barra de ferramentas exibe o codificador realmente em uso.

**Redimensionamento**: como a imagem é reduzida quando a tela remota é maior que a resolução pedida (por ex., uma tela 4K ou Retina reduzida para 1080p). **Baixa latência** (padrão) redimensiona na GPU remota, sem os quadros tocarem a CPU dela, mantendo latência e uso de CPU muito menores; **Texto nítido** redimensiona na CPU remota com um filtro mais nítido para manter textos pequenos legíveis ao reduzir bastante, ao custo de cerca de 10–30 ms a mais por quadro e maior uso de CPU no computador remoto. Sem redimensionamento, ambos são iguais. Se a GPU remota não suportar, a CPU é usada automaticamente.

Além do limite de resolução, a imagem nunca é maior do que o espaço que a janela realmente ocupa: quando a janela é menor que a tela remota, o host redimensiona direto para o tamanho da janela e o console exibe em 1:1 em vez de redimensionar uma segunda vez (texto mais nítido, menos banda). Enquanto você arrasta a borda da janela, a resolução muda quando você parar. No modo tamanho real (1:1), a janela não limita a resolução.

**Aprimoramento (neste dispositivo)**: Desligado / Baixo / Médio / Alto, desligado por padrão. Quando a imagem é menor que a janela e precisa ser ampliada (por ex., uma predefinição 1080p em tela cheia em um monitor 2K / 4K), ela é ampliada na GPU deste computador com um filtro mais nítido (Catmull-Rom) e as bordas de texto são levemente realçadas apenas na luminância; em 1:1 ela é apenas realçada. Sem banda extra e praticamente sem latência extra. Configurações altas também deixam artefatos de compressão (blocos, bordas serrilhadas em textos) mais visíveis, então escolha Baixo em taxas de bits menores. Aplica-se apenas à conexão em foco (miniaturas na visão multitela não são processadas), vale para todas as conexões e é lembrado neste computador. Sem WebGL2, usa o próprio redimensionamento de alta qualidade do navegador (sem nitidez extra). Para obter mais detalhes reais, aumente o limite de resolução e a taxa de bits: o aprimoramento apenas exibe melhor o que foi recebido.

**Cursor local (neste dispositivo)**: ligado por padrão. Um host Windows desenha seu cursor diretamente na imagem enquanto uma janela é arrastada ou redimensionada. Ligado: o cursor deste computador permanece visível e segue sua mão sem atraso, ao lado do cursor (um pouco mais lento) na imagem. Desligado: apenas o da imagem é mostrado. De qualquer forma o mouse continua funcionando por posição e não é travado. Vale para todas as conexões e é lembrado neste computador.

### Microfone

Envie o microfone deste computador para o computador remoto: programas lá (reuniões, digitação por voz, mensagens de voz) ouvem você quando gravam do microfone virtual dele. Desligado por padrão e ativado por conexão (botão de microfone na barra de ferramentas → **Enviar microfone deste computador**); só é enviado enquanto você está visualizando aquela conexão. O navegador pede acesso ao microfone na primeira vez (o console desktop não pede).

- **Hosts Windows** usam a placa de som virtual do Steam Remote Play, **Steam Streaming Microphone** (driver da Valve assinado pela Microsoft). Ele está lá assim que o Steam está instalado no computador remoto e o Steam Remote Play foi usado uma vez; o Airhand não inclui nem instala esse driver. Sem ele, o menu do microfone avisa
- Nos programas do computador remoto, escolha "Microphone (Steam Streaming Microphone)" como dispositivo de gravação, ou defina-o como padrão em Configurações de Som → Entrada lá para que programas que usam o microfone padrão (como digitação por voz do Windows, Win+H) ouçam você diretamente
- Apenas um controlador por vez: outro controlador vê "Outro controlador está usando o microfone remoto" e assume quando aquele parar
- Ainda não suportado quando o computador remoto roda macOS, Linux ou Android (sem botão de microfone); o controlador Android ainda não pode enviar seu microfone

## Idioma

O console e o menu da bandeja estão disponíveis em **Inglês**, **Português (Brasil)** e **Chinês Simplificado**. Por padrão o cliente segue o idioma de exibição do sistema: chinês usa chinês, português usa português do Brasil e os demais usam inglês. Alterne a qualquer momento pelo menu da bandeja (Idioma / Language) ou pelo seletor 中文 / EN / PT no menu do console (ícone de configurações no canto superior direito). A escolha não é salva: a próxima inicialização volta a seguir o idioma do sistema.

Avisos e erros vindos do outro computador ou do servidor são enviados como tipos de mensagem, não texto, então sempre aparecem no **seu** idioma. Os logs (cliente e servidor) são sempre em inglês.
