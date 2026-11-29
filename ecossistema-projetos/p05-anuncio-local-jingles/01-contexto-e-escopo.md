# Anúncio Local + Jingles IA VCA
**Tipo:** projeto iniciado · **Status:** ATIVO — app no repositório `ian1/anuncio-local` (commit fd2b063); 5 roteiros de prospecção; 1 restaurante contatado (caiu na automação dele) · **Prioridade:** ACELERAR

## 1. Escopo
**App Anúncio Local:** nome do negócio → Google Places API (nota e avaliações reais) → estilo musical pela UF (`data/generos-uf.json`, editável; ex.: BA = pagodão baiano 130 BPM) → Gemini escreve a letra (a partir das avaliações), o prompt da música e os prompts das cenas do Veo → usuário gera clipes no **Google Flow** e a música no **app Gemini (Lyria)** com a assinatura → app monta o vídeo em 1 de 3 templates (**Depoimento, Oferta, Karaokê**) e exporta MP4/WebM 1080×1920.
Rotas: `GET /api/status`, `POST /api/negocio`, `POST /api/criativo`. Node 20+, sem dependências, `node server.mjs`, porta 5180, modo demo sem chave.
**Jingles IA VCA (Drive, 13/11/2026):** 5 lanchonetes/pizzarias de VCA; para cada: prompt Lyria, letra de 25 s, sequência de 3 balões no WhatsApp (Cavalo de Troia). Ritmos: piseiro, arrocha, brega funk, sertanejo, 120–128 BPM. "Prompt Master Fundido": nome da empresa no segundo 0; "em Conquista", nunca "na Conquista".

## 2. Premissas e decisões
- Flow é manual: assinatura Google AI Pro/Ultra cobre a interface web, não a API; Veo/Lyria via API são cobrados à parte; automatizar o site do Flow é frágil e pode violar termos.
- Custos: Places Text Search com `reviews` = SKU Enterprise + Atmosphere (conferir franquia); Gemini Flash = centavos por anúncio.

## 3. Stack
Node 20 (server.mjs 195 linhas; public/app.js 254), Google Places API (New), Gemini API (`gemini-flash-latest`), Google Flow/Veo, Lyria, `.env` (`GOOGLE_MAPS_API_KEY`, `GEMINI_API_KEY`, `GEMINI_MODEL`, `PORT`).

## 4. Regras
- Letra baseada em avaliações reais; nunca inventar promoção.
- Prompts musicais sem nome de artista (modelos recusam).
- Amostra entregue grátis; venda é do uso pago/recorrência.

## 5. Público
Comércio local de VCA (lanchonetes, pizzarias) e, por UF, de qualquer cidade.

## 6. Lacunas
Preço não definido no documento. Não há registro de jingle vendido.

## 7. Próximas 3 ações
1. Rodar o app para as 5 empresas do roteiro e gerar 5 jingles de 25 s — 1 h.
2. Enviar os 3 balões para as 4 ainda não contatadas (aprovação manual) — 20 min.
3. Fixar preço-teste: jingle + vídeo 9:16 por R$ 197; pacote mensal com 2 variações R$ 297/mês (hipótese) — 10 min.
