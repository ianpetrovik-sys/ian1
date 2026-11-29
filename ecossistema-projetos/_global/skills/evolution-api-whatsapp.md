# Skill: evolution-api-whatsapp
**Status:** nova (consolida trecho técnico de `whatsapp-sexycanvas-seller`) · **Projeto(s):** avatares-sexy-canvas, fandr-sites, pacote-cadencia

## Objetivo
Subir e operar uma instância WhatsApp na Evolution API com proteção anti-ban, pronta para receber webhooks no n8n/Make.

## Gatilhos
- "conecta o WhatsApp", "cria instância", "bot no WhatsApp", "QR code".

## Instruções passo a passo
1. Evolution API em Docker na VPS (Hostinger) com HTTPS.
2. `POST /instance/create` com: `integration: WHATSAPP-BAILEYS`, `qrcode: true`, `rejectCall: true`, `msgCall` educada, `groupsIgnore: true`, `alwaysOnline: true`, `readMessages: true`, `readStatus: false`, `syncFullHistory: false`.
3. `GET /instance/connect/{instanceName}` → QR ou código de 8 dígitos para parear.
4. Configurar webhook `MESSAGES_UPSERT` → URL do n8n/Make.
5. Envio humanizado: `presence: composing` com delay proporcional ao tamanho (≈ 40 ms/caractere, mín. 1,5 s, máx. 8 s); mensagens longas em 2–3 balões.
6. Ler `data.key.remoteJid` e `data.message.conversation` no webhook.

## Regras / restrições
- Anti-ban: sem disparo em massa frio; máx. ~30 conversas novas/dia por número novo, aquecer o número por 7 dias; opt-out sempre honrado.
- Token da instância no `.env` (`EVOLUTION_API_KEY`).
- Número pessoal do Flavio nunca vira número de bot.

## Formato de saída
Instância conectada (print do status `open`) + URL do webhook registrada + mensagem de teste recebida.
