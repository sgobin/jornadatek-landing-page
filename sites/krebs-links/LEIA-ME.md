# Krebs — página de links (bio do Instagram)

Página própria no estilo Linktree, sem depender do Linktree. Modelo aprovado: **1** (botões brancos, faixa vermelha em cima e verde embaixo).

## Arquivos

```
krebs-linktree/
├── index.html                     página completa (HTML + CSS + JS, sem dependências)
├── LEIA-ME.md                     este arquivo
└── assets/
    ├── fundo.jpg                  céu + pivô + plantação (1080×995, pivô 100%), sem logo/texto
    ├── jornadatek.png             banner da Jornadatek com o caminhão (920×262)
    ├── logo-k-circulo.svg         símbolo K branco no círculo vermelho
    ├── logotipo-krebs-preto.svg   logotipo completo original
    ├── faixa-vermelha.svg         detalhe do canto superior esquerdo
    └── faixa-verde.svg            detalhe do canto inferior direito
```

O logo, as faixas e os ícones também já estão dentro do `index.html` como SVG. Só `fundo.jpg` e `jornadatek.png` são carregados da pasta `assets/`, então a pasta precisa ir junto com o `index.html`.

## O que editar

Tudo fica no bloco `CONFIG`, no topo do `index.html`:

| Campo | O que é |
|---|---|
| `modelo` | 1, 2 (botões vermelhos) ou 3 (sem faixas) |
| `usuario`, `bio` | @krebsind e "60 anos ao lado de quem produz" |
| `cores` | vermelho `#e30613`, verde `#00704a`, verde do texto `#0b5a37` |
| `links` | os 3 botões (ícones: `site`, `linkedin`, `whatsapp`) |
| `banner.url` | para onde vai o "Saiba mais" da Jornadatek |
| `sociais` | ícones do rodapé (`instagram`, `linkedin`, `youtube`) |

## Pendências

- [ ] Endereço real do site
- [ ] Endereço do LinkedIn da empresa
- [ ] Número do WhatsApp (formato `https://wa.me/55DDDNUMERO`)
- [ ] Canal do YouTube
- [ ] Página da Jornadatek

## Fonte

A arte usa Gotham. A página usa **Montserrat** (Google Fonts), que é parecida e gratuita. Se a empresa tiver a licença web da Gotham, dá para trocar no `font-family`.

## Publicação

É um site estático: Netlify Drop (arrastar a pasta), GitHub Pages ou Cloudflare Pages, de graça. O ideal é usar um subdomínio próprio, como `links.SEU-SITE.com.br`, e colocar esse endereço na bio do Instagram.
