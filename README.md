<p align="center">
  <img src="icon.png" width="112" alt="Ícone do Jarvis">
</p>

<h1 align="center">Jarvis · fonte de apps</h1>

<p align="center">
  Os apps que eu uso no iPhone e no iPad, para instalar e atualizar pelo <b>SideStore</b>.<br>
  Dois feitos em casa e dois de código aberto.
</p>

## Adicionar a fonte

No SideStore (ou AltStore Classic), abra **Fontes → +** e cole:

```
https://raw.githubusercontent.com/carlosramosdomiciano/jarvis-apps/main/altstore.json
```

A AltStore PAL não serve: ela só instala apps autenticados pela Apple.

## Os apps

| | App | O que faz | De quem é | Requer |
|:---:|:---|:---|:---|:---|
| <img src="icon.png" width="40" alt=""> | **Jarvis Home** | Controla a casa e acompanha o servidor. Só funciona em aparelhos autorizados. | feito em casa | iOS 26 |
| <img src="icone-youtube-da-alice-512.png" width="40" alt=""> | **YouTube da Alice** | Vídeos escolhidos pela família, guardados no aparelho, sem anúncios. | feito em casa | iOS 26 |
| | **Nuvio** | Filmes e séries das suas próprias fontes, numa biblioteca só. | [NuvioMedia](https://github.com/NuvioMedia/NuvioMobile) · GPL-3.0 | iOS 16.1 |
| | **LocalDevVPN** | Deixa o SideStore instalar e renovar apps sem computador. | [Siam Sadik](https://github.com/SiamSadik/LocalDevVPN), baseado no StosVPN | iOS 14 |

Nuvio e LocalDevVPN são baixados direto do GitHub dos autores, sem alteração. Ajuda com eles é nos repositórios acima.

### Jarvis Home

Portão, TV, ar-condicionado, clima, usina solar, faturas de energia, internet, servidor e uso de IA, num app só. Tem widget, botões na Central de Controle, botão de Ação, Siri e avisos quando algo falha.

<p align="center">
  <img src="screenshots/jarvis-home-1-resumo.png" width="190" alt="Resumo">
  <img src="screenshots/jarvis-home-2-casa.png" width="190" alt="Casa">
  <img src="screenshots/jarvis-home-3-controle-tv.png" width="190" alt="Controle da TV">
  <img src="screenshots/jarvis-home-4-portao.png" width="190" alt="Portão">
</p>
<p align="center">
  <img src="screenshots/jarvis-home-5-usina-solar.png" width="190" alt="Usina solar">
  <img src="screenshots/jarvis-home-6-ia.png" width="190" alt="IA">
  <img src="screenshots/jarvis-home-7-desempenho.png" width="190" alt="Desempenho">
  <img src="screenshots/jarvis-home-8-internet.png" width="190" alt="Internet">
</p>
<p align="center"><sub>Dados fictícios.</sub></p>

### YouTube da Alice

Início com um botão para cada canal, player em tela cheia, busca por texto ou voz e Configurações protegidas para a criança não mexer. Não tem ligação com o YouTube nem com o Google.

<p align="center">
  <img src="screenshots/youtube-da-alice-1-inicio.png" width="190" alt="Início">
  <img src="screenshots/youtube-da-alice-2-player.png" width="190" alt="Player">
  <img src="screenshots/youtube-da-alice-3-busca.png" width="190" alt="Busca">
</p>
<p align="center"><sub>Desenhos de exemplo.</sub></p>

## Permissões

| App | O que pede ao iPhone |
|:---|:---|
| **Jarvis Home** | Face ID, rede local, localização (só com o app aberto), microfone, reconhecimento de fala, notificações e atualização em segundo plano |
| **YouTube da Alice** | Rede local, microfone, reconhecimento de fala e a pasta de vídeos no app Arquivos |
| **Nuvio** | Rede local e áudio em segundo plano |
| **LocalDevVPN** | Criar uma VPN no aparelho |

O motivo de cada uma está na página do app, no SideStore. A lista é lida do próprio arquivo de instalação.

## Versões beta

Só o Nuvio tem betas no momento. Para receber, ligue **Ajustes do SideStore → Beta Testing → Beta Updates**. A chave vale para todos os apps. Desligada, só chegam as estáveis.

## Conta Apple gratuita

Cabem 3 apps por vez, contando o SideStore, e cada assinatura vale 7 dias (o SideStore renova). Para caber mais, o [LiveContainer](https://github.com/LiveContainer/LiveContainer) roda vários apps num lugar só. O Nuvio funciona bem dentro dele. Instale o Jarvis Home fora, senão os avisos em segundo plano não chegam.

## Segurança

- Aqui ficam só os arquivos de instalação, as imagens e a fonte. O código do Jarvis Home e do YouTube da Alice é privado.
- Cada versão feita em casa passa por uma busca de senhas e chaves antes de ser publicada.
- Os apps de casa levam o endereço do próprio servidor, que só atende aparelhos autorizados.
- Nada de anúncios nem de rastreamento nos apps feitos em casa.

## Instalar pelo computador

Baixe o `.ipa` em [Releases](https://github.com/carlosramosdomiciano/jarvis-apps/releases) e instale com o iloader ou o Sideloadly, usando a sua conta Apple.

<sub>Projeto pessoal, sem ligação com os autores dos outros apps. Os nomes citados pertencem aos respectivos donos.</sub>
