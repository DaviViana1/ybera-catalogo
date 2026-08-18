# Ybera Paris - Catálogo Minimalista & Gestão

Catálogo digital interativo e painel administrativo para produtos Ybera Paris.

## 🚀 Tecnologias

- **HTML5 / CSS3 / JavaScript (ES6+)**
- **Tailwind CSS** (via CDN)
- **Supabase** (Banco de dados e autenticação)
- **Vercel** (Hospedagem e distribuição global)

## 📁 Estrutura do Projeto

```text
├── index.html            # Aplicação principal (Catálogo e Painel Admin)
├── vercel.json           # Configurações de rotas e headers de segurança Vercel
├── .vercelignore         # Arquivos ignorados no deploy da Vercel
├── .env.example          # Modelo de variáveis de ambiente Supabase
├── package.json          # Metadados do projeto
└── README.md             # Documentação
```

## ⚙️ Configuração Local

1. Clone o repositório:
   ```bash
   git clone <URL_DO_REPOSITORIO>
   cd "04. Ibera"
   ```

2. Crie seu arquivo `.env` com base em `.env.example`:
   ```bash
   cp .env.example .env
   ```

3. Inicie um servidor local:
   ```bash
   npx serve .
   ```

## 🌐 Deploy na Vercel

O projeto está pronto para deploy estático na Vercel:
- **Build Command**: Deixar em branco / Nenhum (projeto estático)
- **Output Directory**: `.` (raiz)
- **Framework Preset**: `Other`
