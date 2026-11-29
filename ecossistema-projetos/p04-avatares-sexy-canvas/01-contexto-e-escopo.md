# AVATARES — criativos-amostra Sexy Canvas + vendedor no WhatsApp
**Tipo:** projeto iniciado (skills operacionais prontas; nenhum cliente registrado nas fontes) · **Status:** ATIVO em construção · **Prioridade:** MANTER (alimenta FANDR e Aura)

## 1. Escopo
Fluxo AVATARES: estudar a empresa → achar o desejo do consumidor → montar o **Sexy Canvas** (André Diamand) → Big Idea, hook, copy, storyboard, prompts de imagem/vídeo (cinematográfico 9:16, close-ups, luz proposital) → **amostra real** gerada no Pippit Nest → abordagem por WhatsApp/DM. Depois do fechamento: assistente vendedor no WhatsApp (Evolution API + LLM aberto + Make/n8n) com Sexy Canvas + **Lightcopy** (Leandro Ladeira).

## 2. Premissas
- Amostra pronta em minutos sustenta a régua de 5–10 conceitos personalizados por semana (1 dia = 1 hora).
- O Pippit Nest interpreta o prompt; não reescrever nem resumir o prompt do Canvas.
- Escopo do Pippit = gerar e baixar; publicar em contas de clientes fica para depois (ver `depois.md`).

## 3. Stack
Pippit API (`https://www.pippit.ai/api/biz/v1/skill/{upload_file,submit_run,get_thread}`, chave `PIPPIT_ACCESS_KEY` em `~/.pippit/secrets.json` chmod 600) · Evolution API (Docker) · Ollama/Llama 3 (ou Groq) · Make.com (blueprint) ou n8n · HyperFrames (amostra grátis) · Canva.

## 4. Regras de negócio
- Avisar consumo de créditos Pippit e esperar confirmação antes de gerar.
- Nunca afirmar sucesso sem `ret == "0"` e estado `completed`.
- Assistente: humanização radical, proibido "Olá! Como posso ajudar?", proibido travessão, mensagens curtas em balões, sem promessa milagrosa nem escassez falsa.
- Instância: `rejectCall`, `groupsIgnore`, `alwaysOnline`, `readMessages`, presença "composing".
- Oferta recorrente (skill anuncio-video-9x16): "8 criativos por mês para vocês impulsionarem".

## 5. Público
Negócios locais que já rodam anúncio no Instagram (sinal de verba) em VCA; nichos com desejo forte (beleza, estética, biohacking feminino — ex.: Aura Longevity).

## 6. Tom
Desejo (ID: poder, vaidade, status), contorno de dores do Ego/Superego (obsolescência, impostora, exaustão silenciosa), entregue com leveza Light Copy.

## 7. Fontes
Skills `sexy-canvas-pippit`, `whatsapp-sexycanvas-seller` (+ templates/system_prompt_template.md, references/make_blueprint_guide.md; references/api_reference.md é placeholder vazio), `anuncio-video-9x16`. Drive: "Sexy Canvas: Campanha Estratégica Profunda".

## 8. Lacunas
Não há preço da recorrência "8 criativos/mês" (hipótese em `fandr-oferta-escada`). Sem registro de prospect abordado.

## 9. Próximas 3 ações
1. Escolher 5 negócios de VCA com anúncio ativo (Biblioteca de Anúncios Meta) — 30 min.
2. Rodar `sexy-canvas-diagnostico` em 1 deles e gerar amostra grátis (HyperFrames) — 1 h.
3. Enviar com a mensagem-padrão "fiz uma versão nova pra vocês" — 10 min.
