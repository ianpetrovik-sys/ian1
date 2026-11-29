# Skill: ponte-code
**Status:** existente (fonte: `ponte-code`) · **Projeto(s):** todos (infra pessoal)

## Objetivo
Levar um prompt/plano gerado no Cowork/chat para uma sessão interativa do Claude Code no Windows, já na pasta certa e com o prompt digitado.

## Gatilhos
- "manda pro Code", "envia pro Claude Code", "abre no Code", "/code", "joga isso no Claude Code".

## Instruções passo a passo
1. Montar prompt autossuficiente: objetivo, contexto, caminhos absolutos, critérios de aceite, como testar. Credenciais → apontar para `.env`.
2. Escolher cwd (padrão: `C:\Users\mestr\Desktop\#FLAVIO\PROJETOS PROFISSIONAIS\PROJETO DEV MASTER BLASTER`).
3. Salvar em `_handoff\prompts\AAAAMMDD-HHMMSS-<slug>.md` e sobrescrever `ULTIMO.md`.
4. Disparar via Desktop Commander (powershell): `ponte.ps1 -Arquivo "<arquivo>" [-Pasta "<cwd>"]`.
5. Confirmar: "Abri o Claude Code em <pasta> com o prompt (<modo>, <N> caracteres). Confira e aperte Enter."

## Regras / restrições
- Deep link `claude-cli://open?cwd=...&q=...` (Claude Code ≥ 2.1.91). Prompt ≤ 1000 caracteres vai inteiro; maior → link manda ler o arquivo (limite de 5.000 do `q`).
- Nada roda até o Flavio apertar Enter.
- Log em `_handoff\log.md`.

## Formato de saída
1 linha de confirmação + caminho do prompt salvo. Falhou → link manual em bloco de código ou comando PowerShell para colar.
