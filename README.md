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

### Conduit
App nativo e de código aberto ([cogwheel0/conduit](https://github.com/cogwheel0/conduit), GPL-3.0) para o Open WebUI. No Jarvis, é o chat com a IA local: respostas em tempo real, voz, imagens e arquivos.
Esta fonte só aponta para o **IPA oficial** publicado pelo autor, sem nenhuma modificação.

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
