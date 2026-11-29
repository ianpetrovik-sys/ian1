# Skill: deploy-hostinger
**Status:** existente (fontes: `hostinger:hosting-deploy-static-site`, `node-hostinger-deploy`, seção 3 de `metodo-paginas-dinheiro-hostinger`) · **Projeto(s):** fandr-sites, pequeno-cerebro, neurohabit, anuncio-local

## Objetivo
Publicar site estático ou app Node na Hostinger (ou Vercel como alternativa rápida) com HTTPS, sem vazar credenciais.

## Gatilhos
- "publica", "sobe pra Hostinger", "coloca no ar".

## Instruções passo a passo
1. Confirmar domínio/subdomínio e pasta pública (`public_html/<slug>`) no hPanel.
2. Variáveis: `HOSTINGER_HOST`, `HOSTINGER_PORT`, `HOSTINGER_USER`, `HOSTINGER_PASSWORD` (ou chave SSH), `HOSTINGER_REMOTE_DIR`.
3. `.gitignore` com `.env`, `.env.*`, `*.pem`, `*.key`, `secrets/`, `credentials/` ANTES do 1º commit.
4. Script idempotente (SFTP preferido; FTP passivo só se exigido) que envia só a pasta de produção.
5. Deploy de teste em subdomínio → validar HTTPS, links, CTA, mobile → destino final.

## Regras / restrições
- Não apagar/sobrescrever fora de `HOSTINGER_REMOTE_DIR`. Cada cliente em seu slug.
- SSL ativo antes de mandar link. Publicar em domínio de cliente só com autorização.

## Formato de saída
Link HTTPS funcionando + print mobile + lista de arquivos enviados (sem segredos).
