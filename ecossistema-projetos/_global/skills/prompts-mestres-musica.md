# Skill: prompts-mestres-musica
**Status:** existente (fonte: `prompts-mestres`, precedência sobre style boxes dos canais) · **Projeto(s):** os 4 canais musicais

## Objetivo
Fonte única de estilo para o Suno, extraída dos metadados das faixas aprovadas e calibrada pelo BPM medido.

## Gatilhos
- SEMPRE antes de gerar qualquer faixa no Suno.

## Instruções passo a passo
1. Colar o prompt-mestre do projeto (ver `01-contexto-e-escopo.md` de cada canal), trocando só o que está entre colchetes.
2. Gerar 3–4 variações.
3. Rodar `suno-qa`; descartar fora de ±6 BPM do alvo ou travar com `atempo`.
4. Só então título, descrição e corte vertical.

## Regras / restrições
- Medições de referência (out/2026): BEAThoven 125→129,2 (Ré# maior); Cadência 118→112,0 (Dó menor); OHRWURM DE 129,2 / FR 143,6 (Fá maior); Clarão 117,5 (Lá menor).

## Formato de saída
Prompt pronto em inglês + checklist "nunca entra" do projeto.
