# Implantação: servidor de retransmissão e console web

[← Voltar para o README](../README.pt-BR.md) · [English](deploy.md) · [简体中文](deploy.zh-CN.md)

## Servidor de retransmissão

O servidor escuta em **UDP 4433**. Na primeira inicialização ele gera um certificado autoassinado no diretório `data/` ao lado de `docker-compose.yml`. **Guarde esse diretório**: os clientes reconhecem o servidor pela impressão digital do certificado, e ele armazena o banco de dados SQLite com os códigos de controle fixos dos hosts (`airhand.db`, além dos arquivos `-wal` / `-shm` enquanto o servidor roda). Todo host que mantém seu código (o cliente desktop com seu `config.toml`, Android) recebe o mesmo código de volta a partir dele, não importa quanto tempo tenha ficado offline.

Variáveis de ambiente (veja `docker-compose.yml`):

| Variável | Padrão | Descrição |
|---|---|---|
| `AIRHAND_LISTEN` | `0.0.0.0:4433` | Endereço de escuta (UDP) |
| `AIRHAND_CERT` / `AIRHAND_KEY` | `data/cert.pem` / `data/key.pem` ao lado do binário (`/data/cert.pem` / `/data/key.pem` na imagem Docker) | Caminhos do certificado; gerados automaticamente se ausentes; a pasta `data/` é criada se não existir |
| `AIRHAND_CERT_NAMES` | `airhand,localhost` | SANs gravados em um certificado gerado automaticamente |
| `AIRHAND_DB` | `airhand.db` ao lado do certificado (por padrão `data/airhand.db` ao lado do binário) | Banco SQLite com os códigos de controle fixos (código, hash do segredo do host, último acesso). Sem ele, códigos de hosts offline poderiam ir para outros hosts (um host ainda recupera seu código se ninguém o pegou). Se não puder ser aberto, o servidor mantém os códigos em memória e registra um erro |
| `AIRHAND_MAX_SESSIONS` | `4` | Máximo de controladores simultâneos por host |
| `AIRHAND_MAX_CONNS_PER_IP` | `128` | Máximo de conexões simultâneas por endereço IPv4 / prefixo IPv6 /64 (um console web usa uma por aba do navegador; aumente se muitos hosts compartilharem um mesmo IP público) |
| `AIRHAND_NEW_CODES_PER_IP` | `30` | Máximo de novos códigos de controle por endereço IPv4 / prefixo IPv6 /48 a cada 10 minutos (recuperar um código existente não conta) |
| `AIRHAND_CONNECTS_PER_MINUTE` | `6` | Máximo de conexões por minuto de um endereço IPv4 / prefixo IPv6 /64 para o mesmo host (nunca menor que `AIRHAND_MAX_SESSIONS`; aumente se muitos controladores atrás de um IP público conectarem ao mesmo host) |
| `RUST_LOG` | `info` | Nível de log |

A imagem é baseada em distroless e tem cerca de 28 MB. Roda como root dentro do contêiner, para que o volume montado `data/` seja gravável independentemente do dono (o Docker o cria como root se não existir). Em um host Linux com Docker rootful, os arquivos criados lá pertencem ao root: use `sudo` para lê-los, fazer backup ou excluí-los.

**Buffers UDP**: o servidor configura os buffers de envio e recepção do socket para 8 MiB (o padrão do sistema é apenas cerca de 208 KB, o que uma rajada de vídeo a dezenas de Mbps enche rapidamente, descartando lotes inteiros de pacotes: engasgos e picos de latência). O kernel Linux limita silenciosamente qualquer valor acima de `net.core.rmem_max` / `wmem_max` (não pode ser alterado dentro do contêiner; configure no host), e o servidor registra um aviso ao iniciar quando isso acontece:

```bash
sudo sysctl -w net.core.rmem_max=8388608 net.core.wmem_max=8388608
# para manter após reiniciar:
echo -e 'net.core.rmem_max=8388608\nnet.core.wmem_max=8388608' | sudo tee /etc/sysctl.d/90-airhand.conf
```

## Console web (Docker)

O controlador também pode rodar em um contêiner: inicie-o com Docker Compose e abra uma porta no navegador para acessar o console, sem instalar ou compilar nada no computador de onde você controla. É o mesmo console da versão desktop (várias sessões, visão multitela, qualidade, som, área de transferência…); os computadores controlados ainda rodam o cliente Airhand.

```bash
cd web
AIRHAND_SERVER=relay.example.com:4433 AIRHAND_SERVER_FP=<impressão digital do certificado> docker compose up -d
# ou: cp .env.example .env, edite-o e rode apenas docker compose up -d
```

Depois abra em um navegador:

- No computador que executa o contêiner: `http://localhost:8080`
- De outros computadores: `https://<endereço deste computador>:8080`

A mesma porta fala HTTP e HTTPS. Os navegadores só oferecem decodificação de vídeo WebCodecs em páginas seguras (HTTPS ou localhost), então use `https://` de outros computadores (se abrir via `http://`, a página exibe um link para o endereço `https`). O certificado é autoassinado, gerado na primeira inicialização e mantido em `web/data/` (um bind mount; guarde esse diretório para o navegador não avisar de novo); na primeira vez o navegador alerta sobre o certificado e você escolhe continuar para o site. Requer Chrome / Edge, Safari 16.4+ ou Firefox 130+.

Variáveis de ambiente (veja `web/docker-compose.yml` e `web/.env.example`):

| Variável | Padrão | Descrição |
|---|---|---|
| `AIRHAND_SERVER` | (obrigatório) | Endereço `host:porta` do servidor de retransmissão |
| `AIRHAND_SERVER_FP` | vazio | Impressão digital do certificado do servidor. Vazio significa que o certificado é memorizado na primeira conexão (`data/server-trust.txt`) e outro diferente é recusado depois; apague esse arquivo se o servidor realmente receber um novo certificado |
| `AIRHAND_NAME` | `Airhand Web` | O nome mostrado na bandeja do host indicando quem está controlando |
| `AIRHAND_WEB_IDENTITY` | `controller-key.txt` ao lado de `AIRHAND_WEB_CERT` (`/data/controller-key.txt` na imagem) | A identidade de criptografia ponta a ponta do console web (uma chave privada compartilhada por todas as abas, permissão 600). Computadores pareados com o console web o reconhecem por esta chave; sem onde armazená-la, a chave vive em memória e cada reinicialização exige parear novamente. A criptografia ponta a ponta termina no console web, então a máquina que o executa pode ver a imagem (veja [Segurança](security.pt-BR.md#criptografia-de-ponta-a-ponta)) |
| `AIRHAND_WEB_PASSWORD` | vazio | Senha de acesso: o navegador mostra uma janela de login, qualquer nome de usuário serve. Vazio significa que qualquer pessoa que alcançar a porta pode usar o console (conectar a um computador ainda exige o código de controle dele) |
| `AIRHAND_WEB_PORT` | `8080` | Porta publicada no host Docker |
| `AIRHAND_WEB_CERT_NAMES` | `localhost` | Nomes / IPs gravados no certificado HTTPS gerado (separados por vírgula). Liste o endereço realmente utilizado se quiser que o sistema confie no certificado |
| `AIRHAND_WEB_CERT` / `AIRHAND_WEB_KEY` | `/data/cert.pem` / `/data/key.pem` | Caminhos do certificado HTTPS; para usar seu próprio certificado, coloque-o em `web/data/` (ou altere estes caminhos) |
| `RUST_LOG` | `info` | Nível de log |

- Cada aba do navegador é um console separado com sua própria conexão ao servidor de retransmissão; fechar ou recarregar a aba desconecta suas sessões (o navegador pergunta antes enquanto houver sessões). Se a conexão com o serviço web cair, a página reconecta e as sessões retomam sozinhas
- Os quadros são confirmados somente depois que o navegador os recebe, de modo que o controle de fluxo do host cobre também o trecho serviço-navegador e um link lento aí não faz quadros acumularem. A latência na barra de ferramentas é a ida e volta serviço-host mais a ida e volta navegador-serviço, então execute o serviço perto do navegador (na mesma rede local, por exemplo)
- A área de transferência é a do navegador: texto copiado no computador remoto é gravado na área de transferência deste computador (enquanto a página está em foco); texto copiado aqui é enviado ao voltar para a página, o que exige permissão do navegador para ler a área de transferência (Chrome / Edge perguntam na primeira vez). O Firefox não permite que páginas leiam a área de transferência por conta própria, então lá sincroniza apenas do lado remoto para cá
- Fora de tela cheia, o navegador reserva alguns atalhos (Ctrl+W, Ctrl+T…) para si; em tela cheia o Chrome / Edge travam o teclado, então a tecla Win, Alt+Tab e afins vão para o computador remoto
- Atrás de um proxy reverso (para seu próprio domínio e certificado): redirecione para `http://…:8080` do contêiner, encaminhe WebSockets (`/ws`) e preserve o cabeçalho `Host` (ou defina `X-Forwarded-Host`), caso contrário o WebSocket é rejeitado como cross-site. Subcaminhos também funcionam
- A imagem é baseada em distroless, roda como root dentro do contêiner (como a do servidor de retransmissão, para que `web/data/` seja gravável qualquer que seja o dono; no Docker rootful os arquivos pertencem ao root no host), e tem cerca de 30 MB. Precisa apenas de UDP de saída (para o servidor de retransmissão) e desta única porta TCP de entrada
