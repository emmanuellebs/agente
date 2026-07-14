# agente

Plugin do Claude Code com um subagent (`frontend-engineer`) especializado no
design system do produto **Workhub** (SaaS B2B multi-tenant sobre
SharePoint/Modern Microsoft).

## O que tem aqui

- `agents/frontend.md` — subagent que conhece de cor a paleta, tipografia,
  espaçamento e catálogo de componentes CSS do Workhub, extraídos do
  ambiente real do cliente e confirmados no código-fonte dos pilotos SPFx
  `wh-gameficacao-piloto` e `wh-planejamento-ci-piloto`.

## Escopo

Este agente é **exclusivo para Workhub**. Ele não deve ser usado em outros
produtos/clientes — não tem paleta genérica, só a do Workhub, e vai recusar
(ou avisar) se pedirem pra sair desse padrão.

Também sabe empacotar e publicar SPFx (PnP PowerShell), mas **travado a um
único site**: `https://workhubdemo.sharepoint.com/sites/wh_cliente21`.
Ele nunca guarda credencial no repo — todo login é interativo (browser), e
qualquer comando de escrita (`Add-PnPApp`, `Install-PnPApp`, `Publish-PnPApp`)
é mostrado a você antes de rodar, esperando confirmação.

### Pré-requisito pra usar a parte de deploy

```powershell
Install-Module -Name PnP.PowerShell -Scope CurrentUser
```
Você precisa ter permissão de App Catalog (tenant ou site collection) em
`wh_cliente21` — sem isso os comandos falham (o que é o comportamento certo).

## Instalação local (desenvolvimento)

```bash
claude --plugin-dir ./agente
```

## Instalação via marketplace pessoal

```
/plugin marketplace add emmanuellebs/agente
/plugin install agente@agente
```

## Uso

O agente é acionado automaticamente quando você pede pra criar, editar ou
revisar UI (SPFx web part, HTML/CSS/SCSS, protótipo de tela). Para forçar:

```
Use o subagent frontend-engineer para revisar este componente.
```

## Fontes dos tokens

- `Workhub_Gameficacao_Documentacao_FrontEnd.docx` (Julho/2026)
- `src/webparts/planejamentoCi/PlanejamentoCiWebPart.module.scss`
- `src/webparts/planejamentoCiAnalytics/PlanejamentoCiAnalyticsWebPart.module.scss`

Se o design system do Workhub mudar, atualize `agents/frontend.md` e suba uma
nova versão (`version` no `plugin.json`).
