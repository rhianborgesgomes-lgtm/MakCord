# Sintonia — chamadas de vídeo entre amigos

App de página única (`index.html`) para chamadas de vídeo, compartilhamento de tela e chat, feito para rodar **de graça no GitHub Pages**, sem servidor próprio.

## Como funciona

- É um site 100% estático (um `index.html`). Não existe backend, banco de dados ou login com senha.
- A conexão de vídeo/áudio é **peer-to-peer via WebRTC**, usando a biblioteca [PeerJS](https://peerjs.com/).
- Para dois navegadores se encontrarem, eles precisam de um "servidor de sinalização" — o app usa o servidor público e gratuito da PeerJS (`0.peerjs.com`) só para essa etapa inicial. Depois que a chamada conecta, o áudio/vídeo trafega direto entre os dois computadores.
- Cada pessoa entra com um **nome de usuário** (sem senha). Esse nome vira o identificador pelo qual os amigos te chamam. Não há lista de contatos nem "sala": você liga direto para o usuário do amigo, como discar um número.

## Publicando no GitHub Pages

1. Crie um repositório novo no GitHub (pode ser público ou privado, se você tiver GitHub Pro/Team para Pages privado).
2. Coloque o `index.html` (e este `README.md`, opcional) na raiz do repositório.
3. Vá em **Settings → Pages**.
4. Em "Build and deployment", escolha **Deploy from a branch**, branch `main`, pasta `/root`.
5. Salve. Em ~1 minuto o GitHub te dá uma URL do tipo `https://seu-usuario.github.io/nome-do-repo/`.
6. Mande esse link para seus amigos. Cada um abre, digita um nome de usuário e já dá pra ligar.

**Importante:** WebRTC exige HTTPS (exceto em `localhost`). O GitHub Pages já serve tudo em HTTPS por padrão, então funciona sem configuração extra.

## Usando o app

1. Abra o site → digite um nome de usuário → **Entrar**.
2. Para ligar para alguém: digite o nome de usuário exato que essa pessoa escolheu → **Chamar**.
3. Quem recebe a chamada vê um aviso na tela inicial com **Aceitar** / **Recusar**.
4. Durante a chamada:
   - 🎤 muta/desmuta o microfone
   - 📷 liga/desliga a câmera
   - 🖥️ compartilha a tela (capturada a **1280×720, 30fps**) — clique de novo, ou use o botão "Parar compartilhamento" do próprio navegador, para voltar à câmera
   - ⚙️ abre o painel de dispositivos: trocar **microfone** e **saída de áudio** (fone/caixa) sem sair da chamada
   - 💬 abre o chat de texto (mensagens vão direto entre os dois, também via WebRTC)
   - ☎ encerra a chamada

## Limitações que vale saber

- **Um a um (1:1).** Não é uma sala com várias pessoas ao mesmo tempo — isso exigiria um servidor de mídia (SFU) e é bem mais complexo. Se quiser evoluir para grupo, dá pra usar algo como [mediasoup](https://mediasoup.org/) ou [LiveKit](https://livekit.io/), mas aí já não roda só como site estático.
- **Sem persistência.** Se a pessoa fechar a aba, ela some. Não há histórico de mensagens salvo.
- **Depende do servidor público da PeerJS** só para o "aperto de mão" inicial (achar o outro peer). Ele tem limite de uso razoável para uso pessoal entre amigos, mas não é garantido para produção. Se começar a falhar muito ou você quiser mais controle/privacidade, rode seu próprio [PeerServer](https://github.com/peers/peerjs-server) (é um pacote npm simples, pode subir de graça em Render/Fly.io/Railway) e aponte para ele em `PEER_OPTS` no topo do `<script>` do `index.html`.
- **Redes muito restritas (NAT simétrico, firewalls corporativos)** às vezes não conseguem conectar direto e precisam de um servidor **TURN** para retransmitir a mídia. O app usa o STUN/TURN padrão gratuito do Google/PeerJS, que resolve a maioria dos casos entre amigos em casa; se alguém não conseguir conectar, essa é a causa mais provável — a solução é configurar um TURN próprio (ex. via [Twilio](https://www.twilio.com/docs/stun-turn) ou [Cloudflare Calls](https://developers.cloudflare.com/calls/)) em `PEER_OPTS.config`.
- **Trocar de microfone/saída de áudio**: a troca de saída de áudio (`setSinkId`) funciona em Chrome/Edge/Opera, mas **não é suportada no Firefox nem no Safari** — nesses navegadores o app avisa e você troca pelo controle de volume do sistema mesmo.
- Nomes de usuário são só para diferenciar as pessoas nessa sessão — qualquer um pode entrar com qualquer nome. Não use isso como controle de acesso sério; é pensado para um grupinho de amigos que confia entre si.

## Personalizando

Tudo está em um único arquivo `index.html` (HTML + CSS + JS), então é fácil mexer:
- Cores, tipografia e o "disco de sinal" pulsante estão nas variáveis CSS no topo do `<style>`.
- Resolução/fps da câmera e da tela ficam em `VIDEO_CONSTRAINTS` e `SCREEN_CONSTRAINTS` no `<script>`.
