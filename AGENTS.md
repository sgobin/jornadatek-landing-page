# Landing Pages KREBS — Memória do Projeto

Repositório central para as landing pages institucionais e de campanhas publicadas sob o domínio `*.aoladodequemproduz.com.br`.

## Infraestrutura, Domínio e Hospedagem
- **Domínio / DNS:** `aoladodequemproduz.com.br` registrado no Registro.br com nameservers delegados para a **Cloudflare** (plano **Free Website**).
- **Conta Cloudflare:** `richard@sgobin.com.br` (`Richard@sgobin.com.br's Account`, Account ID `560453f40d6534f57e445270bab88f36`).
- **Hospedagem:** **Cloudflare Workers Static Assets** (custo R$ 0/mês — ativos estáticos puros com banda e requisições ilimitadas, sem consumir cota de Workers nem builds remotas).
- **Padrão de subdomínio:** todas as landing pages são publicadas como subdomínios de `*.aoladodequemproduz.com.br` com `custom_domain: true`, `workers_dev: false` e `preview_urls: false`.

## Estrutura do Repositório
- `sites/<slug>/` — Cada landing page fica isolada em sua própria pasta, com seu `wrangler.jsonc`, HTML/CSS/JS e `assets/`.
- `shared/` — Kit web compartilhado da marca Krebs: fontes Gotham WOFF2 (`shared/fonts/`), logos oficiais em SVG (`shared/logos/`) e tokens CSS oficiais (`shared/tokens.css`).
- `.agents/skills/krebs-marca/` — Skill oficial com o **BrandBook Revendas Krebs 2024**, diretrizes verbais/visuais e os 9 arquivos oficiais de logo (SVG, PNG e PDF). **Sempre consultar esta skill ao criar ou revisar qualquer landing page.**
- `docs/` — Templates e utilitários reutilizáveis (ex.: `docs/google-apps-script.gs` para captura gratuita de leads no Google Sheets).
- `arquivos/` — Materiais brutos locais (ignorado no Git e fora de qualquer deploy).

## Landing Pages Publicadas

| Slug | URL de Produção | Worker Cloudflare | Pasta |
|---|---|---|---|
| `jornadatek` | `https://jornadatek.aoladodequemproduz.com.br` | `jornadatek` | `sites/jornadatek/` |
| `krebs-irrigacao` | `https://krebs-irrigacao.aoladodequemproduz.com.br` | `krebs-irrigacao` | `sites/krebs-links/` |

## Como Publicar uma Landing Page
1. Certifique-se de que o Wrangler está autenticado (`npx wrangler whoami`).
2. Na raiz do projeto, execute o deploy apontando para o `wrangler.jsonc` da LP desejada:
   ```bash
   npx wrangler deploy -c sites/<slug>/wrangler.jsonc
   ```
   Exemplo para a JornadaTEK:
   ```bash
   npx wrangler deploy -c sites/jornadatek/wrangler.jsonc
   ```
3. Cada `wrangler.jsonc` monta automaticamente sua pasta limpa `_site/` (apenas arquivos públicos), envia somente o que mudou e mantém o domínio customizado + HTTPS ativos sem afetar as demais LPs.

## Como Criar uma Nova Landing Page
1. Consulte a skill `.agents/skills/krebs-marca/SKILL.md` para voz, paleta (`#E30613`, `#1D1D1B`, `#FFFFFF`), tipografia (Gotham) e regras de aplicação do logo.
2. Crie a pasta `sites/<slug>/` aproveitando fontes, logos SVG e tokens de `shared/`.
3. Crie `sites/<slug>/wrangler.jsonc` com `"name": "<slug>"`, `"workers_dev": false`, `"preview_urls": false` e `pattern: "<slug>.aoladodequemproduz.com.br"` com `"custom_domain": true`.
4. Se houver formulário de leads, configure uma planilha no Google Sheets usando `docs/google-apps-script.gs` e aponte `config.js` para a URL `/exec`.
5. Atualize a tabela **Landing Pages Publicadas** neste arquivo.

## Restrições e Cuidados Importantes
- **Nunca publicar `arquivos/`:** a pasta local `arquivos/` (~330 MB de brutos) é ignorada pelo Git e deve ficar fora de qualquer `_site/`.
- **Limite de 25 MiB por arquivo na Cloudflare:** manter todos os arquivos públicos abaixo desse limite (`sites/jornadatek/assets/video/jornada-dia-zero-web.mp4` tem ~19 MB).
- **Metadados sociais:** manter `og:image` e `twitter:image` apontando para a URL absoluta da respectiva LP (ex.: `https://jornadatek.aoladodequemproduz.com.br/assets/img/og-share.jpg`).
- **Formulários de leads em produção:** arquivos `config.js` (`leadEndpoint`) enviam leads diretamente para planilhas de produção (Google Sheets via Apps Script). Nunca submeter dados de teste em produção ao validar páginas.
