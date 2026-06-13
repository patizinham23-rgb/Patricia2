# Minerais de Ferro Gallery 🪨

> E-commerce de gemas e minerais de coleção, gerado com Google Stitch AI.

## 🌐 Páginas

| Arquivo | Descrição |
|---------|-----------|
| `index.html` | Página Inicial |
| `sobre.html` | Sobre Nós |
| `produto.html` | Detalhes do Produto |
| `contato.html` | Contato |

---

## 🚀 Como Publicar

### Opção 1 — Netlify (Recomendado, grátis)

1. Acesse [netlify.com](https://netlify.com) e crie uma conta gratuita
2. Clique em **"Add new site" → "Deploy manually"**
3. Arraste a pasta `site/` para a área de upload
4. Pronto! O site fica online em segundos com URL automática

### Opção 2 — Vercel (grátis)

1. Acesse [vercel.com](https://vercel.com) e crie uma conta
2. Instale o Vercel CLI: `npm install -g vercel`
3. Dentro da pasta `site/`, rode:
   ```bash
   vercel deploy
   ```

### Opção 3 — GitHub Pages (grátis)

1. Crie um repositório no [GitHub](https://github.com)
2. Faça upload desta pasta `site/`
3. Vá em **Settings → Pages → Source: GitHub Actions**
4. O workflow `.github/workflows/deploy.yml` faz o deploy automaticamente

### Opção 4 — Hospedagem tradicional (cPanel, etc.)

1. Compacte os arquivos `.html` em um `.zip`
2. Acesse o gerenciador de arquivos do seu provedor
3. Faça upload para a pasta `public_html/`

---

## 💻 Rodar localmente

```bash
# Opção 1: Python (sem instalar nada)
python -m http.server 3000

# Opção 2: Node.js
npx serve . -p 3000

# Acesse: http://localhost:3000
```

---

## 🛠️ Stack

- HTML5 semântico
- Tailwind CSS (via CDN)
- Google Fonts: Hanken Grotesk + Work Sans
- Material Symbols Outlined
- Sem dependências de build!

---

*Gerado com Google Stitch AI + Antigravity IDE*
