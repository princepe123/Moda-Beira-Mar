# Tema Shopify (Liquid) — Moda à Beira-Mar

Esta branch contém uma conversão do site estático (HTML/CSS/JS) para um **tema Shopify Online Store 2.0 válido**, para ser ligado ao GitHub no admin da loja (`04z0fg-c1.myshopify.com`).

## Estrutura do tema (raiz do repositório)

```
layout/theme.liquid          shell HTML + CONFIG/R gerados a partir das definições do tema
templates/                   index, product, cart, page, page.produto, page.nossa-loja, 404
sections/                    main-index, main-product, main-cart, main-page, main-404
snippets/whatsapp-button.liquid
assets/                      style.css, app.js, produtos.js, fotos/
config/settings_schema.json  definições editáveis no editor de temas (dados da loja, cores, portes...)
config/settings_data.json    valores por defeito atuais
locales/                     pt-PT.default.json, en.default.json
```

Os ficheiros do site estático (`index.html`, `css/`, `js/`, `fotos/`) continuam na raiz e o GitHub Pages continua a funcionar na `main`.

## Passos no admin da Shopify (uma vez)

1. **Criar 2 páginas** em *Loja online > Páginas*:
   - handle `produto` (título "Produto") — usado em `/pages/produto?id=N`
   - handle `nossa-loja` (título "Nossa Loja")
2. **Ligar o tema ao GitHub**: *Loja online > Temas > Ligar tema* (ou "Adicionar tema > Conectar a partir do GitHub"), conta `princepe123`, repositório `Moda-Beira-Mar`, **filial `vibe/tema-shopify-12679f`** (ou `main` depois do merge desta PR).
3. O tema entra como **não publicado** — pré-visualiza, e quando estiver tudo bem carrega em **Publicar**.
4. Editar textos/cores/WhatsApp/morada: *Personalizar tema* (usa `config/settings_schema.json`), ou no GitHub e o Shopify sincroniza.

## Notas

- O catálogo continua a vir de `assets/produtos.js` e o checkout continua via WhatsApp + carrinho local (igual ao site estático). Para usar produtos/carrinho nativos da Shopify (com checkout próprio) é uma evolução separada.
- Produtos: `/pages/produto?id=<id>`; carrinho: `/cart` (rota nativa); loja física: `/pages/nossa-loja`.
- As imagens em `assets/fotos/` são servidas via `asset_url` (hash automático da Shopify).
