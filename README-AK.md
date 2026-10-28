# Banco da Família Florianópolis — LP

**Cliente:** LIS ARTHA SERVICE LTDA (CNPJ 67.688.587/0001-44), franquia Banco da Família em Florianópolis/SC
**Cidade:** Florianópolis/SC, unidade no Rio Tavares (Rod. Francisco Magno Vieira, 528)
**Objetivo:** (1) dar à Meta os dados da empresa no rodapé para verificação da BM; (2) destino de campanha, levando ao WhatsApp +55 48 8433-9830 com mensagem pré-preenchida por seção

## Stack

HTML e CSS puros, runtime do Claude Design (`support.js`), libs locais em `vendor/`:
React 18.3.1, ReactDOM, GSAP 3.12.5 + ScrollTrigger e MapLibre GL 4.7.1 (mapa da unidade).
Sem framework, sem bundler, sem build.

```
index.html          página (LP BF Florianopolis.dc.html exportada do Claude Design)
mapa-unidade.html   mapa da unidade, carregado em iframe na seção "A unidade"
support.js          runtime do Claude Design (não editar)
vercel.json         clean URLs + cache de assets
vendor/             React, ReactDOM, GSAP, ScrollTrigger, MapLibre
assets/             img/, marca/, icons/, favicons e og-image.jpg
```

## Deploy — Vercel

Import do repo · Framework Preset **Other** · Root Directory na raiz ·
sem Build/Install Command, sem Output Directory.

## Edições sobre o exportado

- Importado via MCP DesignSync (não pelo zip). 18 imagens vieram inteiras; `p01-confeiteira-decorando-bolo.jpg`
  e `r06-igreja-ribeirao-da-ilha.jpg` vieram truncadas (limite de 256 KiB do MCP) e foram geradas a partir do
  original do pacote de briefing, no mesmo tamanho em pixels usado no Claude Design (1000×1500 e 1800×1200).
- Favicon `simbolo-bf-favicon.png` copiado do pacote de briefing (mesmo arquivo, 18.559 bytes); gerados `favicon-32.png` e `favicon-180.png`.
- Ícones SVG (Lucide + WhatsApp) sem o bloco de metadados C2PA; traçados idênticos.
- `<head>` estático: `lang="pt-BR"`, title, description, canonical, Open Graph, `twitter:card`, favicons, theme-color.
- `assets/og-image.jpg` (1200×630): captura do topo da página.
- React/ReactDOM/GSAP/ScrollTrigger servidos de `vendor/` com `defer`; removidos os `<script>` de jsdelivr do `<helmet>`.
- `mapa-unidade.html`: MapLibre servido de `vendor/` (era unpkg), `lang="pt-BR"` e `noindex`.
  Os tiles continuam vindo de tiles.openfreemap.org.

## Pendências

- **URL real da Vercel / domínio** (bfflorianopolis.com.br em contratação): trocar o placeholder
  `https://banco-da-familia-florianopolis-lp.vercel.app/` em `canonical`, `og:url`, `og:image` e `twitter:image`.
- **Meta Pixel**: só depois da BM verificada. O código já dispara `fbq('track','Contact')` em cada CTA
  (ids `cta-*`) e `ViewContent` na seção de linhas, se `window.fbq` existir. Colar o pixel no `<head>` real.
- **Aviso de cookies** está desligado (prop `avisoDeCookies: false`): ligar junto com o pixel.
- **Política de privacidade**: o modal ainda mostra "[Texto da política ... — A CONFIRMAR]".
- **BF Agro** (prop `unidadeOperaBfAgro: false`): confirmar se a unidade opera a linha.
- **Posição do pino no mapa** é estimada por geocodificação: conferir no local.
- Fotos reais da unidade: a pedir à cliente.

Última atualização: 28/10/2026
