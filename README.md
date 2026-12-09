<p align="center">
  <img src="icon.png" width="128" alt="Ícone do Jarvis">
</p>

<h1 align="center">Jarvis · central de aplicativos</h1>

<p align="center">
  Os apps que eu uso no iPhone e no iPad, reunidos numa fonte só do <b>SideStore</b> / AltStore,<br>
  para instalar, renovar e atualizar tudo do mesmo lugar.
</p>

---

## Adicionar a fonte

No **SideStore** (ou AltStore Classic): **Fontes → +**, e cole:

```
https://raw.githubusercontent.com/carlosramosdomiciano/jarvis-apps/main/altstore.json
```

As versões novas aparecem sozinhas na aba de atualizações.

> **AltStore PAL não funciona com esta fonte.** A PAL só instala apps notarizados pela Apple, e os IPAs daqui são para assinar com a sua própria conta Apple (SideStore, AltStore Classic, LiveContainer, Sideloadly).

## Apps desta fonte

| App | De quem é | O que faz | Atualização |
|:---|:---|:---|:---|
| **Jarvis Home** | próprio | central de controle da casa e do servidor | compilado no servidor, publicado em até 10 min |
| **Conduit** | [cogwheel0](https://github.com/cogwheel0/conduit) · GPL-3.0 | chat com a IA do servidor (Open WebUI) | segue as releases oficiais do autor |
| **Nuvio** | [NuvioMedia](https://github.com/NuvioMedia/NuvioMobile) · GPL-3.0 | player de mídia | segue as versões estáveis oficiais do projeto |

Para os apps de terceiros, esta fonte **só aponta** para os IPAs oficiais publicados pelos autores no GitHub. Nada é hospedado, alterado ou recompilado aqui, e suporte e problemas ficam com os autores.

### Conta Apple gratuita: 3 apps e LiveContainer

Uma conta Apple gratuita permite **3 apps ao mesmo tempo** (o SideStore já ocupa um) e cada assinatura **vale 7 dias**. O SideStore renova tudo sozinho. Para caber mais apps, o [LiveContainer](https://github.com/LiveContainer/LiveContainer) (que já traz o SideStore embutido) roda vários apps dentro dele ocupando um lugar só:

| Onde instalar | Apps | Por quê |
|:---|:---|:---|
| normal (ocupa lugar) | **Jarvis Home** | os avisos de falha em segundo plano só funcionam fora do LiveContainer |
| dentro do LiveContainer | **Nuvio**, **Conduit** | apps comuns, funcionam bem sem segundo plano nem widgets |

## Jarvis Home
<img src="icon.png" width="64" align="right" alt="">

A Central de Controle do meu servidor de casa no iPhone e no iPad: Home Assistant, IA local (Ollama + Open WebUI), IA na nuvem opcional, agente de programação e monitoramento da máquina.

- **Estado:** dezenas de checagens automáticas (serviços, containers, acessos, segurança, Home Assistant, IA), cada aviso com a sugestão de correção.
- **Desempenho:** CPU, memória, GPU, temperatura, disco e rede, com histórico de até 24 h.
- **Registro:** eventos dos últimos 14 dias e os programas que mais consomem no momento.
- **Acessos:** atalhos que abrem direto o app certo (Home Assistant, Conduit, OpenClient, Termius, Tailscale).
- **Avisos de falha** em segundo plano e ações rápidas (reiniciar a IA, o chat ou o Home Assistant).
- **iOS 26 ou mais novo**, visual Liquid Glass, 100% nativo (SwiftUI).

<p align="center">
  <img src="screenshots/jarvis-home-1-resumo-escuro.png" width="160" alt="Resumo">
  <img src="screenshots/jarvis-home-2-desempenho-escuro.png" width="160" alt="Desempenho">
  <img src="screenshots/jarvis-home-3-servicos-escuro.png" width="160" alt="Serviços">
  <img src="screenshots/jarvis-home-4-registro-escuro.png" width="160" alt="Registro">
  <img src="screenshots/jarvis-home-5-acessos-escuro.png" width="160" alt="Acessos">
</p>
<p align="center"><sub>Resumo · Desempenho · Serviços · Registro · Acessos — capturas com dados fictícios de demonstração.</sub></p>

**Só funciona dentro da VPN privada (Tailscale) do servidor.** Para qualquer outra pessoa, o app não acessa nada.

## Segurança e privacidade

- **Só instaladores aqui.** O código-fonte do Jarvis é privado. Este repositório tem apenas a fonte `altstore.json`, o ícone, as capturas e as Releases com os IPAs do Jarvis Home.
- **Cada IPA do Jarvis é verificado antes de publicar:** procura de segredos com o [gitleaks](https://github.com/gitleaks/gitleaks), conferência do identificador do app e de que não há nenhum endereço além do da própria Central.
- **Apps de terceiros:** só entram versões cujo download sai das Releases oficiais do próprio projeto no GitHub.
- **Sem senha nem chave dentro do app**, e nenhuma coleta de dados: o Jarvis Home fala só com o servidor de casa, pela rede privada.

## Como as versões chegam aqui

```
Jarvis Home: mudança no código (privado) → o servidor compila o IPA (Linux + xtool)
             → confere (gitleaks, identificador, endereços) → Release aqui + altstore.json
Conduit/Nuvio: o servidor olha as versões oficiais dos autores a cada 10 min → altstore.json
                                    ↓
                     o SideStore mostra a atualização
```

## Instalação sem SideStore

Baixe o `.ipa` em [Releases](https://github.com/carlosramosdomiciano/jarvis-apps/releases) (ou nas releases oficiais dos apps de terceiros) e instale com o iloader, o Sideloadly ou outra ferramenta de sideload, assinando com a sua conta Apple.

---

<sub>Projeto pessoal, sem ligação oficial com os autores dos apps de terceiros. Home Assistant, Tailscale, Open WebUI, Conduit, Nuvio, SideStore, AltStore, LiveContainer e demais nomes pertencem aos seus respectivos donos.</sub>
