# PinottiTech Website

Este repositório contém o código-fonte do site oficial da **PinottiTech**, focado em serviços de tecnologia e suporte.

## 🚀 Tecnologias

- **HTML5**: Estrutura semântica.
- **Tailwind CSS**: Estilização via CDN para desenvolvimento rápido.
- **JavaScript**: Ícones (Lucide) e pequenas interações.

## 📂 Estrutura do Projeto

- **`index.html`**: Página temporária de "Em Construção" (Coming Soon).
- **`home.html`**: Página principal do site (em desenvolvimento/rascunho). Use este arquivo para continuar o desenvolvimento do site completo.
- **`wrangler.toml`**: Configuração para deploy no Cloudflare Pages.

## ☁️ Deploy (Cloudflare Pages)

### Via GitHub Actions (Automático)
O projeto conta com CI/CD configurado. A cada push na branch `main`, o deploy é feito automaticamente.

**Configuração Necessária no GitHub:**
Vá em `Settings > Secrets and variables > Actions` e adicione:
- `CLOUDFLARE_API_TOKEN`: Seu token de API do Cloudflare.
- `CLOUDFLARE_ACCOUNT_ID`: Seu ID de conta do Cloudflare.

### Via Wrangler (Manual)
Para fazer o deploy manual via terminal:

```bash
npx wrangler pages deploy .
```


© 2026 PinottiTech. Todos os direitos reservados.
