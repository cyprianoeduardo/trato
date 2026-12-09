# Organização do produto — Trato

> Do planejamento à fiscalização, tudo bem tratado.

Versão inicial — 09/12/2026. Diretriz de trabalho aprovada para evolução; detalhes operacionais sujeitos a revisão.

## Propósito

O Trato é uma plataforma independente, aberta e modular para gestão de contratações e contratos. Desenvolvemos o produto a partir das necessidades dos usuários, com simplicidade, acessibilidade, visão sistêmica e rastreabilidade. A própria gestão do produto deve praticar esses princípios.

## Como trabalhamos

Discovery e Delivery são atividades contínuas e complementares. Não se confunde dor com pedido de funcionalidade, nem hipótese com fato. Uma dor pode originar várias oportunidades; soluções podem atender a várias dores. Não se exige um registro separado para cada elo quando não agregar valor.

| Registro | Pergunta | Onde registrar |
|---|---|---|
| Visão e objetivos | Por que existe e o que deve melhorar? | Documentação versionada |
| Dor e evidência | O que dificulta o trabalho real? | Linear, com origem |
| Oportunidade | Qual necessidade devemos atender? | Linear |
| Hipótese e experimento | O que pode resolver e como aprender? | Linear |
| Decisão | O que escolhemos e por quê? | Documentação versionada, vinculada à issue |
| História | O que o usuário precisa conseguir fazer? | Linear |
| Implementação e teste | Como entregamos e verificamos? | GitHub e Linear |
| Validação | A dor diminuiu? | Linear, com evidências |

O fluxo é uma rede de relações, não uma cascata obrigatória. Uma Opportunity Solution Tree pode representar objetivo, oportunidades, alternativas e experimentos; o User Story Mapping organiza histórias pela jornada.

## Fontes oficiais

- **ChatGPT / Laboratório de Produto:** exploração, relato de dores, referências, prototipação e síntese. Preservar título, data e link de conversa quando disponível. Não usar como única fonte de decisões.
- **Linear / workspace próprio do Trato:** registros de discovery e delivery, relações, prioridades e estado. Usar os identificadores nativos das issues; evitar duplicar backlog. Nunca misturar com workspaces de outras organizações.
- **GitHub / repositório Trato:** visão, conceitos, princípios, regras de negócio, decisões, arquitetura, implementação e testes versionados.
- **Wiki do GitHub:** porta de entrada e índice de navegação. Preferir resumos e links para a documentação canônica, evitando cópias divergentes. A Wiki deve indicar a versão ou a referência do documento correspondente.

O repositório é público. Não publicar dados pessoais, identificadores de contratos reais, documentos internos ou evidências sensíveis. Registrar dores generalizadas; manter evidência privada no local apropriado, com referência acessível somente aos autorizados.

## Captura de dores sem burocracia

O usuário pode relatar livremente o que aconteceu, sem preencher formulário. A triagem transforma o relato em um registro estruturado, mantendo a origem separada da interpretação. Não inventar frequência, severidade, medida, prioridade ou data. Registrar desconhecidos como não avaliados.

Campos mínimos: título, relato (literal, se disponível, ou síntese identificada), origem, usuário afetado, contexto, impacto percebido ou potencial, necessidade, área, estado de validação. Quando disponíveis, acrescentar evidências, frequência, severidade, oportunidades relacionadas e critérios para validação. Um relato confirmado por uma pessoa não equivale a validação generalizada.

## Organização inicial do Linear

Usar uma equipe e um backlog enxuto. Tipos propostos: Dor, Oportunidade, Hipótese, Experimento, Decisão, Funcionalidade, História, Bug e Tarefa técnica. Usar labels/modelos compatíveis com o workspace; configurar apenas o necessário inicialmente.

Discovery: capturado → em investigação → validado ou descartado. Delivery: backlog → planejado → em desenvolvimento → em revisão → concluído. A conclusão da implementação não equivale à validação de resultado. Registrar razões de descarte e revisão de hipótese.

A priorização considera impacto, frequência, alcance, confiança nas evidências, alinhamento estratégico e esforço, sem atribuir valores fictícios. Manter o volume de issues controlado e promover apenas oportunidades que precisam de investigação ou trabalho.

## Rastreabilidade

- Vincular dor ↔ oportunidade ↔ hipóteses/experimentos ↔ decisão ↔ história ↔ PR/teste ↔ resultado.
- Usar links e relações nativas; evitar duplicar IDs e descrições. Identificadores provisórios de captura não substituem o ID do Linear.
- Cada história deve indicar a necessidade relacionada, critérios de aceitação e, quando aplicável, referência à decisão/regra de negócio.
- Cada PR deve referenciar a issue correspondente e indicar testes ou justificativa para sua ausência.
- Registrar a evidência original, data, proveniência e limites; não apagar a decisão anterior quando substituída.
- Medir resultados quando possível: tempo, erros, retrabalho, carga cognitiva, qualidade ou outro indicador relevante. Definir baseline e meta quando existirem dados.

## Memória de produto

Conceitos e princípios não são tarefas descartáveis. Devem permanecer navegáveis e receber referências aos casos que os motivaram. Primeiros conceitos a consolidar: visão sistêmica, mapa de contratações, rastreabilidade por concepção, artefatos inteligentes, separação entre pensar e redigir, redução de carga cognitiva, prevenção de erros, modularidade e independência.

Diretórios sugeridos, a evoluir sem duplicar a estrutura já existente:
- docs/product/: visão, estratégia, glossário, princípios, jornadas, conceitos, discovery, decisões.
- docs/design/: princípios, referências, padrões e design system.
- docs/domain/: modelo de domínio e regras de negócio.
- docs/architecture/: arquitetura e ADRs.
- docs/quality/: estratégia de testes e rastreabilidade.

Registros de decisão: PDR (produto), DDR (design), ADR (arquitetura). PDR e DDR são convenções locais inspiradas nos ADRs. Conteúdo mínimo: contexto, alternativas, decisão, justificativa, consequências, estado, data e referências. Não criar documentos para decisões triviais.

## Exemplo de captura

Dor: fragmentação das informações de saldo contratual. Necessidade: consultar saldo confiável e contextualizado sem recompor informações manualmente. Uma alternativa não deve ser presumida como solução antes da investigação. Registro inicial: [DOR-001](discovery/DOR-001.md).

## Referências metodológicas

Continuous Discovery Habits (Teresa Torres); Opportunity Solution Tree; Jobs to Be Done; User Story Mapping; Dual Track Agile; registros de decisão e rastreabilidade de requisitos. São referências, não processos burocráticos obrigatórios.

## Próximos passos

1. Consolidar conceitos e visão já discutidos, com origem e estado.
2. Configurar o workspace correto do Linear e modelos mínimos.
3. Registrar dores existentes e novas; vincular oportunidades quando justificadas.
4. Mapear jornadas e organizar a primeira árvore de oportunidades.
5. Priorizar o MVP e validar resultados.
6. Publicar na Wiki um índice desta documentação, com links canônicos.

Nenhuma dessas etapas exige adiar a captura de uma nova dor.
