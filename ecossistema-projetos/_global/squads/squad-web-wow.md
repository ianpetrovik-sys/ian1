# Squad Web Wow (compartilhado: FANDR, Pequeno Cérebro, NeuroHabit, landing pages de qualquer projeto)
**Status:** existente (fonte: `web-design-squad-orchestrator` + pipeline `fandr-site-wow`); completado com papéis de pesquisa e QA

## Objetivo
Site premium publicado em até 2 h, com marca, design system de referência real, camada wow controlada e portão de qualidade.

## Agentes
| Agente | Persona | Especialidade | Skill |
|---|---|---|---|
| Estrategista de Marca | Diretor de branding | Onliness, arquétipo, voz, paleta | `fandr-brand-wow` |
| Pesquisador | Investigador de dado público | Brief sem lacunas | `pesquisa-publica-cliente` |
| Estrategista de Página | Copy de conversão | Público, oferta, ação única, objeções | `launch-page-strategy`, `copywriting` |
| Curador de Referência | Bibliotecário do `_vibe-kit` | 3 refs ranqueadas | `vibe-ref-picker`, `visual-benchmarking` |
| Arquiteto de DS | Extrator de design system | `design-system.html` | `vibe-design-system` |
| Construtor | Front-end | `index.html` só com classes do DS | `vibe-page-builder`, `frontend-design` |
| Motion/3D | Diretor de movimento | Efeito leve → GSAP → hero 3D (máx. 1 pesado) | `efeitos-3d-web`, `gsap-scroll`, `hero-3d-organico`, `cinematic-scroll` |
| Diretor de Imagem | Fotógrafo virtual | Imagens sem cara de IA | `imagens-realistas-comerciais` |
| QA Visual | Crítico de "eu teria orgulho?" | Screenshots, Lighthouse ≥ 80, a11y | `gpt-astra-engine` |
| Publicador | DevOps | HTTPS no ar | `deploy-hostinger` |

## Fluxo de trabalho
Marca (se faltar) → Pesquisa → Estratégia de página → Referência → DS → Página → Motion/3D + Imagem → QA (reprova volta para Motion) → Publicação → print mobile enviado.

## Portão wow (QA)
Primeira dobra impressiona em 3 s no celular · zero estilo inventado · hover em todo botão/card · sem placeholder · CTA WhatsApp sem rolar e repetido no fim · < 3 s / Lighthouse mobile ≥ 80 · screenshot desktop+mobile · "eu teria orgulho?".
