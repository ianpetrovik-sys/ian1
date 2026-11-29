# Squad Estúdio Musical (compartilhado pelos 4 canais)
**Status:** completado (as skills por canal existiam isoladas; faltavam papéis de QA, corte vertical, publicação e leitura de dados)

## Objetivo
Uma linha de produção única: prompt-mestre → faixa medida → capa → Shorts → SEO → publicação → leitura da métrica-única. Cada canal pluga o seu Diretor.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Diretor do Canal | Varia: BEAThoven Director / Diretor Criativo Clarão / Agente OHRWURM / Agente Cadência | Conceito, letra/obra, fase, posicionamento | `beathoven`, `clarao-consciente`, `ohrwurm`, `pacote-cadencia` |
| Produtor Suno | Engenheiro de prompt musical | Aplica prompt-mestre, gera 3–4 variações | `prompts-mestres-musica` |
| Engenheiro de QA | Técnico de áudio cético | BPM, tom, Hz, intro, `atempo` | `suno-qa` |
| Diretor de Arte | Designer de capa por paleta do canal | Logo, banner, thumb 16:9, fundo 9:16 | `imagens-realistas-comerciais`, `nano-banana`, Midjourney |
| Editor de Cortes | Editor de Shorts | Corte no refrão/drop, legenda grande, 9:16 | `video-editing-sync`, `anuncio-video-9x16` |
| SEO & Publicador | Estrategista de YouTube | 3 títulos, descrição com aviso, 15–20 tags, agenda | skill do canal (seção SEO) |
| Analista | Lê 1 número por fase | Retenção de Shorts, tempo médio, áudio reusado | `revisao-semanal-inventario` |

## Fluxo de trabalho
Diretor (conceito) → Produtor (variações) → QA (aprova/atempo/descarta) → Diretor escolhe take (Clarão: pela dicção do refrão) → Diretor de Arte + Editor de Cortes em paralelo → SEO & Publicador → Analista (semanal) → Diretor ajusta o próximo lote.

## Handoffs
- Produtor → QA: arquivos `.wav` + prompt usado.
- QA → Editor: faixa travada + minutagem do drop/refrão.
- Analista → Diretor: os 2 melhores e os 2 piores por retenção.

## Regra de capacidade
1 canal em ACELERAR por vez. Os outros em MANTER (1 Short/dia agendado em lote).
