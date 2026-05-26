# HUGO.DEV — Portfólio

Portfólio profissional de desenvolvimento web. Site estático (HTML, CSS e JavaScript nativo), sem dependências de build.

## Estrutura

```
.
├── index.html      → página única do site
├── logo.svg        → logotipo (vetorial)
├── _headers        → cabeçalhos de segurança (Cloudflare Pages)
├── robots.txt      → diretrizes para buscadores
└── .gitignore      → arquivos ignorados pelo Git
```

## Hospedagem — Cloudflare Pages

Este projeto é publicado via **Cloudflare Pages** conectado ao GitHub.

- **Build command:** _(deixar em branco)_
- **Build output directory:** `/`

A cada `git push` na branch principal, o Cloudflare publica a nova versão automaticamente.

## Rodar localmente

Como é um site estático, basta abrir o `index.html` no navegador.
Para um servidor local (recomendado, evita bloqueios de CSP):

```bash
python3 -m http.server 8080
```

Depois acesse `http://localhost:8080`.

## Segurança

Cabeçalhos configurados em `_headers`: CSP, X-Frame-Options, X-Content-Type-Options,
Referrer-Policy, Permissions-Policy e HSTS.

---

© 2026 Hugo.Dev — Caratinga, MG
