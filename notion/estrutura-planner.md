# Estrutura do Planner no Notion

O Planner é o cérebro operacional do assistente. Fica no Notion (plano gratuito) e é composto por **cinco bancos de dados relacionados**. Todas as propriedades usam nomes genéricos, para servir a qualquer objetivo (estudo, carreira ou negócio). As quatro partes exigidas pelo desafio estão cobertas: plano de ação, rotina, obstáculos e acompanhamento — tudo pivoteado pelo banco de Objetivos.

## Banco de dados 1 — Objetivos

Armazena cada objetivo ativo do assistente.

| Propriedade | Tipo | Exemplo (estudo de caso) |
|---|---|---|
| Nome | Título | Mini-curso de fotografia com celular para iniciantes |
| Tipo | Seleção | Negócio |
| Status | Seleção | Em andamento |
| Prazo | Data | 30/06/2027 |
| Dono | Texto | (fictício) |
| Métrica de sucesso | Texto | 50 alunos nas primeiras 8 semanas |
| Plano de Ação | Relação | vincula ao banco "Plano de Ação" |
| Rotina | Relação | vincula ao banco "Rotina" |
| Obstáculos | Relação | vincula ao banco "Obstáculos e Alternativas" |
| Acompanhamento | Relação | vincula ao banco "Acompanhamento" |

## Banco de dados 2 — Plano de Ação

Quebra o objetivo em tarefas executáveis.

| Propriedade | Tipo | Exemplo |
|---|---|---|
| Tarefa | Título | Gravar aula 1: composição e regra dos terços |
| Objetivo | Relação | Mini-curso de fotografia com celular |
| Etapa | Seleção | Módulo 1 |
| Prioridade | Seleção | Alta |
| Prazo | Data | 15/02/2027 |
| Status | Seleção | Não iniciado / Em andamento / Feito |
| Tempo estimado | Número | 2 (horas) |

## Banco de dados 3 — Rotina

Adapta o plano à rotina semanal da pessoa.

| Propriedade | Tipo | Exemplo |
|---|---|---|
| Dia da semana | Seleção | Segunda-feira |
| Bloco horário | Seleção | Noite (19h–20h) |
| Atividade | Título | Estudar módulo 1 do curso |
| Objetivo | Relação | Mini-curso de fotografia com celular |
| Concluído | Checkbox | ⬜ |

## Banco de dados 4 — Obstáculos e Alternativas

Antecipa problemas e define o Plano B.

| Propriedade | Tipo | Exemplo |
|---|---|---|
| Obstáculo | Título | Não tenho tripé para gravar as aulas |
| Probabilidade | Seleção | Média |
| Impacto | Seleção | Média |
| Plano B / Alternativa | Texto | Apoiar o celular em uma pilha de livros |
| Status | Seleção | Aberto / Mitigado / Resolvido |
| Objetivo | Relação | Mini-curso de fotografia com celular |

## Banco de dados 5 — Acompanhamento

Registra o progresso em check-ins semanais.

| Propriedade | Tipo | Exemplo |
|---|---|---|
| Check-in semanal | Título | Semana 1 |
| Data | Data | 12/02/2027 |
| Progresso (%) | Número | 13 |
| O que funcionou | Texto | Defini os 4 módulos |
| O que ajustar | Texto | Melhorar a iluminação das gravações |
| Objetivo | Relação | Mini-curso de fotografia com celular |

## Relações principais

- Plano de Ação → Objetivo (muitas tarefas pertencem a um objetivo)
- Rotina → Objetivo (muitos blocos pertencem a um objetivo)
- Obstáculos → Objetivo
- Acompanhamento → Objetivo

## Por que essa estrutura

As relações permitem filtrar, por exemplo, "todas as tarefas pendentes deste objetivo" ou "todos os obstáculos abertos". Assim, o assistente tem uma fonte única de verdade: o banco de Objetivos, e os outros quatro bancos espelham as quatro partes do método de planejamento.
