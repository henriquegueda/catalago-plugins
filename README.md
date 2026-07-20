# Catálogo de Plugins — Claude Code

Catálogo filtrável dos **256 plugins do marketplace oficial** da Anthropic (`claude-plugins-official`), com busca por nome/descrição, filtro por categoria e uma seção de **18 recomendados** para quem trabalha com SQL Server, WordPress, Notion, Supabase, marketing e finanças.

## Ver

Abra o [`index.html`](index.html) no navegador. Página única, sem dependências externas (HTML+CSS+JS inline), tema claro/escuro automático.

Para publicar como site: ative **GitHub Pages** (Settings → Pages → branch `main` / root). Fica em `https://henriquegueda.github.io/catalago-plugins/`.

## Instalar um plugin

Dentro do Claude Code:

```
/plugin install <nome>@claude-plugins-official
```

## Fonte dos dados

Gerado a partir do manifesto local `claude-plugins-official/.claude-plugin/marketplace.json`. Muitos plugins exigem autorização OAuth (Notion, Canva, Figma, BigQuery, GitHub…) antes de funcionar.
