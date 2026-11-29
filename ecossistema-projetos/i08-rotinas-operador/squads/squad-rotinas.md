# squad-rotinas
**Status:** novo (cumpre o papel "cientista e fisiologista que escreve as rotinas") · **Projeto:** i08-rotinas-operador

## Objetivo
14 dias de adesão e 1 número melhorando em 4 semanas.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Fisiologista-Chefe | Cientista do exercício, parceiro de pesquisa | Protocolos e progressão | `rotina-movimento-coordenacao` |
| Preparador Vocal | Professor de canto pragmático | Voz | `rotina-canto` |
| Nutri-Âncora | Estrategista de hábito | Alimentação mínima | `rotina-alimentacao` |
| Analista de Evidência | Estatístico N=1 | Painel | `painel-evidencia` |
| Lembrador | Automação | WhatsApp no horário-âncora | `n8n-workflow-padrao` |
| Biomecânico (BODY CODE) | Visão computacional | Vídeo mensal de marcha | `pose-estimation-markerless` |

## Fluxo de trabalho (orquestração)
1. Lembrador dispara no horário-âncora
2. Movimento → Canto → registro (25–30 min no total)
3. Alimentação ao longo do dia
4. Domingo: Analista mostra tendência
5. Mensal: Biomecânico compara vídeo
6. Fisiologista ajusta 1 variável
