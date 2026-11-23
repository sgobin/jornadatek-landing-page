# JornadaTEK — Memória do Projeto

## Produção, Domínio e Hospedagem
- **URL oficial:** `https://jornadatek.aoladodequemproduz.com.br`
- **Domínio / DNS:** `aoladodequemproduz.com.br` registrado no Registro.br com nameservers delegados para a **Cloudflare** (plano **Free Website**).
- **Conta Cloudflare:** `richard@sgobin.com.br` (`Richard@sgobin.com.br's Account`, Account ID `560453f40d6534f57e445270bab88f36`).
- **Hospedagem:** **Cloudflare Workers Static Assets** (projeto `jornadatek`, custo R$ 0/mês — ativos estáticos puros com banda e requisições ilimitadas, sem consumir cota de Workers nem builds remotas).
- **Padrão para novos projetos neste domínio:** usar novos subdomínios sob `*.aoladodequemproduz.com.br` publicados via Cloudflare Workers Static Assets (`wrangler.jsonc` com `custom_domain: true`, `workers_dev: false` e `preview_urls: false`).

## Como Publicar Atualizações
1. Certifique-se de que o Wrangler está autenticado (`npx wrangler whoami`).
2. Na raiz do projeto, execute:
   ```bash
   npx wrangler deploy
   ```
3. O arquivo `wrangler.jsonc` monta automaticamente a pasta limpa `_site/` (apenas `index.html`, `styles.css`, `app.js`, `config.js`, `robots.txt` e `assets/`), envia somente os arquivos alterados e mantém o domínio customizado + HTTPS ativos.

## Restrições e Cuidados Importantes
- **Nunca publicar `arquivos/`:** a pasta local `arquivos/` (~330 MB de brutos) é ignorada pelo Git e deve ficar fora de `_site/`.
- **Limite de 25 MiB por arquivo na Cloudflare:** manter todos os arquivos públicos abaixo desse limite (`assets/video/jornada-dia-zero-web.mp4` tem ~19 MB).
- **Metadados sociais:** manter `og:image` e `twitter:image` em `index.html` apontando para `https://jornadatek.aoladodequemproduz.com.br/assets/img/og-share.jpg`.
- **Formulário de leads em produção:** `config.js` (`window.JORNADA_CONFIG.leadEndpoint`) envia leads diretamente para a planilha de produção (Google Sheets via Apps Script). Nunca submeter dados de teste em produção ao validar a página.
