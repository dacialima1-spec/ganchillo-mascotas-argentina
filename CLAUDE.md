# Ganchillo para Mascotas Argentina — Página de Vendas

Página de vendas HTML estática para o produto de ganchillo (crochê) para mascotas, versão Argentina.

## Estrutura do projeto

```
Ganchillo para mascotas Argentina/
├── index.html          ← ARQUIVO PRINCIPAL (fonte da verdade, editar aqui)
├── app.jsx             ← Componente React de referência (desenvolvimento)
├── tweaks-panel.jsx    ← Painel de ajustes visual (desenvolvimento)
├── site-netlify/
│   ├── index.html      ← Cópia sincronizada do index.html principal
│   ├── netlify.toml    ← Configurações de segurança/cache do Netlify
│   └── robots.txt      ← Permite indexação pelo Google
└── CLAUDE.md           ← Este arquivo
```

## Regras importantes

- **Sempre editar `index.html`** na raiz — ele é a fonte da verdade.
- Após editar, **sincronizar** `site-netlify/index.html` (copiar o index.html para lá).
- Após sincronizar, **recriar o zip** `site-hostinger.zip` com os arquivos de `site-netlify/` se for usar Hostinger.
- Os arquivos `app.jsx` e `tweaks-panel.jsx` são referência de desenvolvimento, não vão para o servidor.

## Produto

- **Nome:** Ganchillo para Mascotas — versão Argentina
- **Idioma:** Espanhol (argentino)
- **Checkout:** Hotmart (links nos botões do HTML — atualizar para links argentinos)
- **Imagens:** hospedadas no Cloudinary
- **Fontes:** Google Fonts (Instrument Serif, Plus Jakarta Sans, JetBrains Mono)
- **Moeda:** ARS (pesos argentinos) — substituir todos os valores em R$

## Status atual

- [ ] Traduzir todo o conteúdo para espanhol argentino
- [ ] Atualizar preços para ARS
- [ ] Atualizar links de checkout do Hotmart (links argentinos)
- [ ] Atualizar meta tags (title, description, og:title, og:description, twitter:*)
- [ ] Revisar imagens e textos alternativos (alt)

## Deploy

- **Netlify:** arrastar a pasta `site-netlify/` em https://app.netlify.com/drop
- **Hostinger:** criar zip com os arquivos de `site-netlify/` e fazer upload no painel
