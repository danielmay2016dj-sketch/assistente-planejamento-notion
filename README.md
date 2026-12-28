# Assistente de Planejamento com IA

Um assistente que transforma qualquer objetivo (estudo, carreira ou negócio) em um plano executável e acompanha esse plano com você. Composto por duas partes:

1. Um **Planner no Notion** (plano de ação, rotina, obstáculos e acompanhamento).
2. Um conjunto de **habilidades** — instruções reutilizáveis que ensinam a IA cada etapa do método de planejamento, para você não repetir prompts a cada conversa.

Este documento apresenta o assistente, seus recursos, instruções, a estrutura do Planner, cada habilidade e uma demonstração prática com um objetivo fictício.

---

## O problema que o assistente resolve

Muitas pessoas têm objetivos (aprender algo novo, mudar de carreira, lançar um negócio) mas não conseguem tirá-los do papel porque:

- o objetivo fica vago ("quero fazer um curso e vender");
- não há um plano dividido em tarefas com prazo;
- o plano não cabe na rotina semanal da pessoa;
- obstáculos aparecem sem um Plano B;
- não existe um acompanhamento periódico que reaja ao que deu ou não deu certo.

O assistente resolve isso ao unir um **Planner estruturado no Notion** com **habilidades de IA** que cobrem o ciclo completo: esclarecer o objetivo → planejar → adaptar à rotina → antecipar obstáculos → revisar o progresso.

## Diferencial

- **Serve para qualquer objetivo:** as habilidades são escritas de forma genérica (não dependem do estudo de caso), então o próximo objetivo começa com o método já pronto.
- **Quatro partes obrigatórias do desafio cobertas:** plano de ação, rotina, obstáculos e acompanhamento, todos relacionados por um banco central de Objetivos.
- **Baixa dependência de ferramentas:** funciona no Notion plano gratuito e em qualquer IA de conversa (ChatGPT, Claude ou similar), sem necessidade de plugin ou integração paga.
- **Método encadeado:** a saída de cada habilidade é a entrada da seguinte.

---

## Recursos do Notion e do ChatGPT usados (e por quê)

| Recurso | Como é usado | Por que escolhi |
|---|---|---|
| Notion — bancos de dados | Cinco bancos relacionados (Objetivos, Plano de Ação, Rotina, Obstáculos e Alternativas, Acompanhamento) | O plano gratuito do Notion permite bancos de dados com relações, suficientes para o método |
| Notion — relações | Cada tarefa, bloco de rotina, obstáculo e check-in se vincula ao objetivo | Cria uma fonte única de verdade e permite filtrar "tarefas pendentes deste objetivo" |
| Notion — propriedades (seleção, checkbox, data, número) | Status, prioridade, probabilidade, impacto, progresso %, conclusão | Dá estrutura visível e filtragem rápida sem precisar de fórmulas complexas |
| ChatGPT (ou outra IA de conversa) | Executa as habilidades respondendo em linguagem natural | Não exige plugin do Notion nem integração paga; funciona com um pedido detalhado por conversa |
| Habilidades reutilizáveis | Instruções salvas que ensinam a IA quando e como responder | Evita repetir prompts a cada conversa; o método fica pronto para o próximo objetivo |

---

## Instruções aplicadas

Cada habilidade tem: nome, descrição, quando usar e instruções de resposta para a IA. Elas são genéricas — servem para qualquer objetivo, não só para o estudo de caso.

1. **Esclarecer e registrar o objetivo** — transforma uma ideia vaga em um objetivo SMART e registra a ficha no Notion.
2. **Transformar o objetivo em plano de ação** — quebra o objetivo em tarefas com etapa, prioridade, prazo e tempo estimado.
3. **Adaptar o plano à rotina** — distribui as tarefas em blocos semanais realistas.
4. **Antecipar obstáculos e definir alternativas** — lista problemas com probabilidade/impacto e cria um Plano B para cada um.
5. **Revisar o progresso** — conduz o check-in semanal com percentual de progresso, o que funcionou e o que ajustar.
6. **Revisão semanal agendada** (extra) — lê os objetivos ativos e prepara a semana seguinte.

Os arquivos detalhados de cada habilidade estão em `habilidades/`.

---

## Estrutura do Planner

Cinco bancos de dados no Notion, com propriedades e relações:

| Banco | Parte do método | Propriedades principais |
|---|---|---|
| Objetivos | Central | Nome, Tipo, Status, Prazo, Dono, Métrica de sucesso + relações |
| Plano de Ação | Plano de ação | Tarefa, Objetivo (relação), Etapa, Prioridade, Prazo, Status, Tempo estimado |
| Rotina | Rotina | Dia, Bloco horário, Atividade, Objetivo (relação), Concluído |
| Obstáculos e Alternativas | Obstáculos | Obstáculo, Probabilidade, Impacto, Plano B, Status, Objetivo (relação) |
| Acompanhamento | Acompanhamento | Check-in, Data, Progresso (%), O que funcionou, O que ajustar, Objetivo (relação) |

Detalhe completo em `notion/estrutura-planner.md`.

---

## Demonstração prática

Estudo de caso fictício: **mini-curso de fotografia com celular para iniciantes** (carreira/negócio), com lançamento previsto para 30/06/2027.

O estudo de caso aplica as seis habilidades ao mesmo objetivo. Exemplo da resposta esperada na **H2 — Transformar o objetivo em plano de ação**:

| Tarefa | Etapa | Prioridade | Prazo | Tempo |
|---|---|---|---|---|
| Definir os 4 módulos do curso | Planejamento | Alta | 15/02/2027 | 3h |
| Escrever roteiro das aulas do Módulo 1 | Conteúdo | Alta | 20/02/2027 | 4h |
| Gravar aulas do Módulo 1 com celular | Produção | Alta | 28/02/2027 | 6h |
| Editar vídeos e exportar | Produção | Média | 05/03/2027 | 5h |

A demonstração completa, com todas as habilidades e a coerência entre elas (objetivo → plano → rotina → obstáculos → acompanhamento → revisão semanal), está em `demo/estudo-de-caso.md`.

Todos os dados da demonstração são fictícios.
