<p align="center">
  <img src="icon.png" width="128" alt="Ícone do Jarvis Home">
</p>

<h1 align="center">Jarvis · fonte de apps para SideStore / AltStore</h1>

<p align="center">
  Instaladores dos apps do <b>Jarvis</b>, um ecossistema de casa inteligente e IA local que roda num servidor doméstico próprio.
</p>

---

## Adicionar a fonte

No **SideStore** (ou AltStore): **Fontes → +**, e cole:

```
https://raw.githubusercontent.com/carlosramosdomiciano/jarvis-apps/main/altstore.json
```

As versões novas aparecem sozinhas na aba de atualizações do app.

## O que é o Jarvis

O Jarvis é o conjunto de serviços de um servidor de casa:

| Parte | O que faz |
|:---|:---|
| **Casa inteligente** | Home Assistant controla o portão, o ar-condicionado, o robô aspirador, a TV e as automações da casa. |
| **IA local** | Modelos de linguagem rodam no próprio servidor (Ollama + Open WebUI). As conversas não saem de casa. |
| **IA na nuvem (opcional)** | Modelos gratuitos na nuvem para tarefas pesadas, com volta automática para o modelo local se a nuvem falhar. |
| **Agente de programação** | OpenCode usando a IA do servidor, acessível do celular. |
| **Central de Controle** | Diagnóstico, desempenho, registro de eventos e atalhos, no computador e no celular. |

Tudo é acessado **só por uma VPN privada (Tailscale)**. Nada fica aberto na internet.

## Apps desta fonte

### Jarvis Home
<img src="icon.png" width="64" align="right" alt="">

A Central de Controle do servidor no iPhone e no iPad.

- **Estado:** dezenas de checagens automáticas (serviços, containers, acessos, segurança, Home Assistant, IA), cada aviso com a sugestão de correção.
- **Desempenho:** CPU, memória, GPU, temperatura, disco e rede, com histórico de até 24 h.
- **Registro:** eventos dos últimos 14 dias e os programas que mais consomem no momento.
- **Acessos:** atalhos que abrem direto o app certo (Home Assistant, Conduit, OpenClient, Termius, Tailscale).
- **Widgets:** tela inicial (pequeno, médio e grande) e tela de bloqueio (circular, retangular e em linha), atualizados a cada ~15 min.
- **iOS 17 ou mais novo.**

<p align="center">
  <img src="screenshots/jarvis-home-1-resumo-escuro.png" width="160" alt="Resumo">
  <img src="screenshots/jarvis-home-2-desempenho-escuro.png" width="160" alt="Desempenho">
  <img src="screenshots/jarvis-home-3-servicos-escuro.png" width="160" alt="Serviços">
  <img src="screenshots/jarvis-home-4-registro-escuro.png" width="160" alt="Registro">
  <img src="screenshots/jarvis-home-5-acessos-escuro.png" width="160" alt="Acessos">
</p>
<p align="center"><sub>Resumo · Desempenho · Serviços · Registro · Acessos — capturas com dados fictícios de demonstração.</sub></p>

### Conduit — app de terceiros (não é deste projeto)

> **Autor:** cogwheel ([@cogwheel0](https://github.com/cogwheel0)) · **Licença:** GPL-3.0
> **Site oficial:** <https://conduit.mobile> · **Código:** [github.com/cogwheel0/conduit](https://github.com/cogwheel0/conduit)
> **Lojas oficiais:** [App Store](https://apps.apple.com/app/id6749840287) · [Google Play](https://play.google.com/store/apps/details?id=app.cogwheel.conduit)

Cliente nativo e de código aberto para o [Open WebUI](https://github.com/open-webui/open-webui): conversa com a IA do seu próprio servidor (inclusive modelos locais via Ollama) ou com APIs compatíveis com OpenAI, com respostas em tempo real, voz, imagens e arquivos. O app sozinho não traz IA: precisa de um servidor seu.

**O que esta fonte faz com ele:** só **aponta** para o IPA oficial nas [Releases do autor](https://github.com/cogwheel0/conduit/releases), para que ele apareça no SideStore/AltStore junto com o Jarvis Home. Nenhum arquivo do Conduit é hospedado, modificado ou recompilado aqui, e as versões acompanham automaticamente as publicações dele. Se você usa a App Store, prefira a versão oficial de lá. Suporte e problemas vão para o [GitHub do autor](https://github.com/cogwheel0/conduit/issues).

Este repositório não tem ligação oficial com o autor do Conduit nem com o projeto Open WebUI.

## Segurança e privacidade

- **Só instaladores aqui.** O código-fonte do Jarvis é privado. Este repositório tem apenas a fonte `altstore.json`, o ícone e as Releases com os IPAs.
- **Cada IPA é verificado antes de publicar:** procura de segredos com o [gitleaks](https://github.com/gitleaks/gitleaks), conferência do identificador do app e de que não há nenhum endereço além do da própria Central.
- **Sem senha nem chave dentro do app.** O servidor reconhece o aparelho pela identidade da VPN. Sem acesso autorizado ao Tailscale do dono, o app não abre nada. Por isso, para outras pessoas, ele não serve para nada.
- **Nenhuma coleta de dados.** O app fala só com o servidor de casa, pela rede privada.

## Como as versões chegam aqui

```
push no código (privado) → GitHub Actions compila o IPA num Mac
        → o servidor confere o IPA (gitleaks, identificador, endereços)
        → publica a Release aqui e atualiza o altstore.json
        → o SideStore mostra a atualização
```

Todo o processo é automático e leva até ~10 minutos depois do build. O Conduit é acompanhado pelas releases oficiais do autor.

## Instalação sem SideStore

Baixe o `.ipa` em [Releases](https://github.com/carlosramosdomiciano/jarvis-apps/releases) e instale com o Sideloadly ou outra ferramenta de sideload, assinando com a sua conta Apple.

---

<sub>Projeto pessoal. Home Assistant, Tailscale, Open WebUI, Conduit e demais nomes pertencem aos seus respectivos donos.</sub>
