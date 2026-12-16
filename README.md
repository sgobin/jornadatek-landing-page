# Landing Pages — KREBS (`*.aoladodequemproduz.com.br`)

Repositório central das landing pages estáticas de alta performance da **KREBS**, hospedadas com custo **R$ 0/mês** em **Cloudflare Workers Static Assets** e captura de leads via **Google Sheets + Apps Script**.

## Landing Pages Ativas

| Projeto | Produção | Pasta |
|---|---|---|
| **JornadaTEK** (Caminhão Escola) | https://jornadatek.aoladodequemproduz.com.br | [sites/jornadatek/](sites/jornadatek/) |
| **KREBS Links** (Bio do Instagram) | https://krebs-irrigacao.aoladodequemproduz.com.br | [sites/krebs-links/](sites/krebs-links/) |

## Estrutura do Repositório

```text
/
├── AGENTS.md                        # Memória do projeto (Cloudflare, regras e catálogo de LPs)
├── .agents/skills/krebs-marca/      # Skill oficial com BrandBook Krebs 2024 e logos oficiais
├── shared/                          # Base web compartilhada (fontes Gotham, logos SVG, tokens CSS)
├── docs/                            # Templates reutilizáveis (ex.: google-apps-script.gs)
├── sites/
│   └── jornadatek/                  # LP JornadaTEK (wrangler.jsonc + arquivos estáticos)
└── arquivos/                        # Brutos locais (fora do Git e fora de qualquer deploy)
```

## Como Publicar Atualizações (1 comando)

Com o Wrangler autenticado na conta Cloudflare (`npx wrangler whoami`), rode na raiz do projeto indicando a LP desejada:

```bash
npx wrangler deploy -c sites/jornadatek/wrangler.jsonc
```

Cada LP possui seu próprio `wrangler.jsonc`, monta sua pasta limpa `_site/` e faz deploy isolado para `<slug>.aoladodequemproduz.com.br` com HTTPS automático, sem interferir nas demais páginas.

## Como Configurar Captura de Leads (Google Sheets)

1. Crie uma planilha no Google Sheets (ex.: `Leads <Campanha> - KREBS`).
2. Clique em **Extensões → Apps Script**.
3. Apague o código inicial e cole todo o conteúdo de [docs/google-apps-script.gs](docs/google-apps-script.gs).
4. *(Opcional)* Preencha `NOTIFY_EMAIL` no topo do script para receber notificação por e-mail a cada novo lead.
5. Salve e clique em **Implantar → Nova implantação**:
   - **Tipo:** `App da Web`
   - **Executar como:** `Eu`
   - **Quem pode acessar:** `Qualquer pessoa`
6. Autorize o acesso à planilha, copie a **URL do app da Web** (termina em `/exec`) e cole no campo `leadEndpoint` do `config.js` da respectiva LP.
