# Skill: economia-tokens
**Status:** existente (fonte: `token-economy`) · **Projeto(s):** todos

## Objetivo
Manter qualidade gastando menos contexto em sessões longas e multi-etapa.

## Gatilhos
- Tarefa com várias etapas, arquivos grandes, muitas idas e voltas, sessão que vai se estender.

## Instruções passo a passo
1. Ler índices antes de arquivos (ex.: `INDICE-REFERENCIAS.md`, `refs.json` com `jq`).
2. Ler só o trecho necessário (offset/limit, grep).
3. Delegar varreduras largas a subagentes e guardar só a conclusão.
4. Não reler arquivo já visto; registrar decisões em arquivo de estado (`findings.md`, `STATUS.md`).
5. Avisar quando um pedido vai gastar muito sem retorno proporcional e propor versão enxuta.

## Regras / restrições
- Modelo pelo tamanho da tarefa: rápido para triagem/formatação, mais forte para arquitetura e escrita crítica.
- Nunca cortar verificação para economizar.

## Formato de saída
Linha de custo estimado quando relevante ("~X min / pesado") + entrega normal.
