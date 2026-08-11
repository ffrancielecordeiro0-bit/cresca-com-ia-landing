# Cresça com IA — Landing Page

Landing page V1 da Cresça com IA. Site estático (HTML puro, sem build).

## Deploy na Vercel
1. Import este repositório na Vercel.
2. Framework preset: "Other" (não precisa de build command).
3. Root directory: raiz do repositório (o `index.html` já está na raiz).
4. Deploy.

## Formulário
O formulário de "Tenho um processo que gostaria de automatizar" envia os dados para o webhook do n8n:
`https://francielecordeiro.app.n8n.cloud/webhook/cresca-lead-automatizar`

Para o formulário funcionar de ponta a ponta, o workflow n8n `Cresça com IA - Landing Page - Captura de Lead` precisa estar **ativo** e com as credenciais (Postgres/Supabase e WhatsApp Business) configuradas.
