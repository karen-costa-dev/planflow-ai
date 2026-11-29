# 🚀 PlanFlow AI

Assistente inteligente de planejamento com Notion e ChatGPT.

## Problema e diferencial
Objetivos vagos dificultam a execução e a revisão. O PlanFlow AI transforma metas em ações verificáveis, adapta o esforço à disponibilidade e oferece alternativas para obstáculos. Seu método é reutilizável em estudos, carreira e negócios.

## Tecnologias
- Notion: cinco bases de dados relacionadas, registros e habilidades reutilizáveis.
- ChatGPT: interpretação de objetivos, aplicação das habilidades e integração com Notion para cadastrar dados.
- GitHub: documentação pública em Markdown, sem expor o Planner privado.

## Estrutura do Planner
| Base | Propriedades |
|---|---|
| Objetivos | Objetivo (título), Prazo (data), Prioridade e Status (seleção), Critério de sucesso (texto), Horas semanais (número) |
| Plano de ação | Tarefa (título), Objetivo (relação), Semana (número), Status (seleção), Entrega (texto) |
| Rotina | Atividade (título), Objetivo (relação), Dia (texto), Minutos (número) |
| Obstáculos | Risco (título), Objetivo (relação), Impacto (seleção), Alternativa (texto) |
| Acompanhamento | Revisão (título), Objetivo (relação), Semana e Progresso (número), Dificuldades e Ajustes (texto) |

As quatro bases dependentes possuem relação com Objetivos. O progresso é registrado manualmente como percentual de etapas concluídas, não como cálculo automático.

## Habilidades e instruções

### Goal Builder
Use quando houver uma meta vaga ou nova. Identifique resultado, motivação, prazo, recursos, restrições e critério mensurável. Pergunte apenas pelos dados essenciais ausentes. Proponha uma meta SMART e confirme premissas. Retorne objetivo, prazo, prioridade, horas disponíveis e critério de sucesso.

### Action Planner
Use com objetivo definido. Divida o resultado em etapas dependentes, estime esforço, distribua no prazo e defina entregas verificáveis. Se não couber, reduza escopo ou negocie prazo. Retorne tabela de tarefa, semana, status e entrega.

### Smart Routine
Use com plano e disponibilidade. Distribua atividades em blocos realistas, reserve pausas e margem, não ultrapasse horas disponíveis. Se faltar disponibilidade, pergunte. Retorne dia, atividade, minutos e alternativa mínima.

### Risk Manager
Use antes da execução ou diante de bloqueios. Identifique riscos, impacto, sinais e alternativas acionáveis. Priorize riscos de maior impacto. Retorne risco, impacto, gatilho e alternativa.

### Progress Review
Use na revisão periódica. Compare entregas previstas e concluídas; calcule percentual por contagem de tarefas, sem inventar progresso. Se não houver dados, solicite evidências. Retorne semana, progresso, dificuldades e ajustes.

### Priority Manager
Use quando houver tarefas concorrentes. Classifique por impacto, urgência e dependências. Preserve entregas essenciais, adie opcionais e explique escolhas. Retorne três prioridades e próximos passos.

### Regra comum
Use qualquer objetivo de estudo, carreira ou negócio. Se solicitado a registrar no Notion, localize o Planner e o objetivo, confira o esquema da base correspondente e preserve registros existentes. Não altere compartilhamento nem exclua dados sem confirmação. Verifique a gravação; se não houver acesso, entregue a resposta em tabela copiável. Não invente informações.

## Demonstração prática
Alex é um personagem fictício, iniciante em Java, com cinco horas semanais. Objetivo: publicar uma API REST CRUD simples em 60 dias, com README e testes básicos. Prazo demonstrativo: 28/01/2027.

| Semana | Entrega |
|---|---|
| 1 | Exercícios de fundamentos Java |
| 2 | Classes e interfaces |
| 3 | Repositório GitHub inicial |
| 4 | Endpoint Spring Boot |
| 5 | Endpoints CRUD |
| 6 | Persistência de dados |
| 7 | Testes básicos |
| 8 | README e publicação |

Rotina cadastrada: segunda a sexta, 60 minutos por dia, alternando teoria, exercícios, código, projeto e revisão. Obstáculos cadastrados: falta de tempo e erros técnicos. Revisão inicial: 0%.

## Testes textuais no ChatGPT
| Habilidade | Entrada | Resposta demonstrada |
|---|---|---|
| Goal Builder | Quero aprender Java; 60 dias e 5h semanais | Publicar API CRUD documentada e testada em 60 dias |
| Action Planner | Meta definida | Oito etapas de até 5h, limitando o escopo a uma entidade CRUD |
| Smart Routine | 1h por dia útil | 50 min de estudo e 10 min de pausa ou margem por sessão |
| Risk Manager | Trabalho reduz tempo disponível | Sessão mínima de 20 min e redistribuição de tarefas |
| Progress Review | Simulação: 2 de 8 etapas concluídas | 25%; próxima etapa Git e GitHub |
| Priority Manager | Atividades concorrentes | Fundamentos, orientação a objetos e CRUD antes de extras |

Os testes foram demonstrados no ChatGPT a partir das instruções recuperadas do Notion. Não representam execução independente no Notion AI. O cenário de 25% é simulado; o registro inicial permanece em 0%. A rotina de 60 minutos inclui a margem sugerida no teste.

## Evidências reais

As capturas abaixo foram recortadas para preservar a privacidade. O plano de ação mostra oito registros, com a coluna de tarefas parcialmente fora da área visível.

### Planner
![Planner](01-planner.jpg)

### Plano de ação
![Plano de ação](02-plano-de-acao.jpg)

### Habilidade ativada
![Goal Builder](03-goal-builder.jpg)

### Execução no Notion AI
![Teste Goal Builder](04-teste-goal-builder.jpg)

O Goal Builder foi executado no Notion AI com a meta fictícia de aprender Java em 60 dias. A resposta propôs uma API de tarefas com Spring Boot e H2, aproximadamente 44 horas, critérios CRUD, validação, cinco testes e documentação. Motivação e prioridade foram explicitadas como informações ausentes ou sugestões. As demais habilidades possuem demonstrações textuais no ChatGPT, não testes independentes no Notion AI.

## Evoluções possíveis
Revisão semanal agendada, integração com calendário, cálculo automático de progresso e novos casos de uso.
