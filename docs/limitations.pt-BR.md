# Limitações conhecidas

[← Voltar para o README](../README.pt-BR.md) · [English](limitations.md) · [简体中文](limitations.zh-CN.md)

## Geral

- A área de transferência sincroniza apenas texto, não arquivos
- O áudio é capturado após o controle de volume do host, portanto um host no mudo envia silêncio
- O microfone do controlador só chega a hosts Windows que tenham o Steam Streaming Microphone (Steam instalado e Steam Remote Play usado uma vez): o Airhand não possui driver próprio de placa de som virtual. Hosts macOS, Linux e Android ainda não o aceitam, e o controlador Android ainda não consegue enviar microfone
- As sessões são criptografadas de ponta a ponta, então o servidor de retransmissão não vê o conteúdo, mas ainda sabe quem conectou a quem, quando e quanto tráfego passou (veja [Segurança](security.pt-BR.md#criptografia-de-ponta-a-ponta))
- O console web é onde a criptografia ponta a ponta termina: a máquina que o executa consegue ver a imagem
- Na primeira conexão a um computador, sua identidade é a vista naquele momento (como no SSH): apenas o código de pareamento (ou comparar o código de segurança) prova que ninguém está se passando por ele
- O caminho direto depende apenas de hole punching: quando ambas as pontas estão atrás de NATs simétricos (comum em CGNAT de operadoras e redes corporativas) e não possuem ambas IPv6 público, ou um firewall bloqueia UDP, ele não funciona e a sessão permanece na retransmissão; não há mapeamento de portas UPnP / NAT-PMP. Quando um caminho direto já estabelecido cai de repente (por exemplo o host troca de rede), o vídeo trava por cerca de um segundo (até o host perceber, voltar para a retransmissão e codificar um keyframe) antes de tentar o caminho direto novamente
- Enquanto o caminho direto está ativo, a faixa de controle é enviada pelos dois caminhos (a retransmissão sempre tem cópia completa) e a faixa bulk (área de transferência, imagens de cursor) apenas pela retransmissão: a retransmissão carrega muito menos tráfego sem vídeo e áudio, mas não zero

## Windows

- O host só roda na sessão do console (a tela física): sessões de Área de Trabalho Remota (RDP) não podem ser controladas
- `Ctrl+Alt+Del` ainda não pode ser enviado (requer `SendSAS`)
- Builds de depuração rodam o host no processo da bandeja, sem direitos de SYSTEM, portanto não capturam nem controlam prompts do UAC e tela de bloqueio (o controlador mostra erro de captura enquanto isso)
- O microfone do controlador é escrito no Steam Streaming Microphone em modo exclusivo quando seus dois dispositivos ("Speakers" e "Microphone" nas configurações de som) têm formatos padrão diferentes (o caso habitual): enquanto o microfone de um controlador está ativo, o Steam Remote Play não pode usá-lo e vice-versa, e ele não abre se "Permitir que os aplicativos assumam o controle exclusivo deste dispositivo" estiver desativado (definir o mesmo formato padrão nos dois dispositivos evita o modo exclusivo). Ele não se torna automaticamente o dispositivo de gravação padrão: escolha-o no programa ou defina-o nas configurações de som manualmente

## macOS

- O host precisa das permissões Gravação de Tela e Áudio do Sistema e Acessibilidade, que apenas o usuário local pode conceder em Ajustes do Sistema; desde o macOS 15 o sistema também pergunta periodicamente se deve continuar permitindo gravação de tela
- A janela de login e a tela de bloqueio não podem ser capturadas nem controladas
- O host não oferece AV1 (os chips Apple atuais só o decodificam por hardware), então AV1 aparece como indisponível no console e HEVC é usado no lugar
- O controlador (WKWebView) não consegue travar o teclado: em tela cheia, Command+Tab, Command+Espaço e similares continuam sendo tratados localmente, então use "Enviar atalho" na barra de ferramentas
- O WKWebView em versões mais antigas do macOS pode não ter decodificação Opus; nesse caso o console avisa que o áudio remoto não pode ser reproduzido

## Linux

- O host suporta apenas desktops **X11**. Sob Wayland apenas aplicativos X11 (XWayland) podem ser vistos e controlados; janelas Wayland nativas ficam pretas e o controlador sugere iniciar sessão com X11 (Xorg). Suporte completo a Wayland exige compartilhamento via xdg-desktop-portal (o usuário local precisa confirmar toda vez) e não está implementado
- O host só tem codificação por software OpenH264 (ainda sem VA-API / NVENC), então o controlador usa H.264
- A tela de bloqueio não pode ser controlada (o protetor de tela captura teclado e mouse)
- A decodificação no controlador depende de WebKitGTK + GStreamer: H.264 exige `gstreamer1.0-plugins-bad` (parsing) e `gstreamer1.0-libav` ou openh264 (decodificação); AV1 / HEVC dependem dos decodificadores GStreamer instalados. Se um formato acabar não produzindo imagem, o controlador muda para o próximo formato disponível por ordem de prioridade

## Console web

- Recarregar ou fechar a aba desconecta suas sessões; Meus dispositivos não é salvo e é limpo ao recarregar a página
- No Firefox, texto copiado localmente não é sincronizado automaticamente para o lado remoto
- Fora de tela cheia alguns atalhos (Ctrl+W…) não chegam ao computador remoto

## Android

Host (compartilhando o celular):

- Sem código de pareamento: alguém novo ou gera uma pergunta (com o código de segurança) ou entra só com o código de controle, se "Perguntar antes de conectar" estiver desligado. Controladores permitidos só são lembrados até o compartilhamento parar
- Toda vez que o compartilhamento inicia, a gravação de tela deve ser confirmada no celular (regra do sistema), e o compartilhamento não pode retomar sozinho depois que o sistema encerra o app
- O controle remoto usa gestos de acessibilidade, então apps que tratam toques por conta própria (jogos…) podem reagir com menos precisão
- A digitação funciona apenas em campos de texto comuns (setas e Tab requerem Android 13+)
- Tela de bloqueio protegida e telas marcadas como seguras aparecem pretas
- Desde o Android 10, apps não podem ler a área de transferência em segundo plano, então ela sincroniza apenas do controlador para o celular
- Compartilhar som requer Android 10+, e alguns apps não permitem capturar seu áudio
- HEVC e AV1 só são oferecidos quando o celular possui codificador **por hardware** para eles (poucos celulares têm codificador AV1 por hardware até agora); caso contrário usa H.264 (com o codificador por software do sistema se não houver H.264 por hardware)

Controlador:

- Um dispositivo por vez; sem sincronia A/V; TVs apenas assistem
- HEVC e AV1 só são usados quando o dispositivo possui decodificador **por hardware** para eles; caso contrário H.264

AV1 (codificação e decodificação) ainda não foi verificado em dispositivo real: o emulador não tem codecs AV1 por hardware.
