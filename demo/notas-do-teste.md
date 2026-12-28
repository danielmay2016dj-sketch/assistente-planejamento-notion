# Notas do teste

## Falhas e ambiguidades por habilidade
**H1**
- Não define os valores de "Tipo" e "Status". Usei "Negócio" e "Em andamento" (este porque H6 filtra por ele).
- "Prazo" é um campo só, mas há dois marcos: lançamento (30/06) e medição (até 25/08).
- "Alunos" não diz se são pagantes. Assumi que sim.
- Manda validar "alcançável" sem coletar audiência, tempo, dinheiro ou preço.
- A descrição diz que "registra no banco", as instruções só mandam apresentar ficha para colar.
- O "por que isso importa" não veio nas respostas; ficou em branco.

**H2**
- Planeja sem saber o tempo disponível (só perguntado em H3). Se as estimativas estourassem, seria preciso voltar.
- Não prevê coluna "Status" nem ID, que H5 e H6 precisam. Acrescentei só o ID.
- Não diz se o plano termina no lançamento ou inclui as 8 semanas de medição. Incluí.
- Limite de 5 tarefas por etapa e 6 etapas coube, sem problema.

**H3**
- "Começando pelas de maior prioridade" conflita com dependências e prazos (T1.3, Média, vem antes de roteiros, Alta). Segui prazo/dependência; isso é um desvio da instrução literal.
- Pede rotina "semanal", mas o plano tem mais de 20 semanas com tarefas diferentes. Criei blocos fixos + distribuição por semana.
- Não pede horário de início; 20:00 é suposição.
- Não diz quanta folga deixar.
- Tarefas de gravação exigem luz, e a disponibilidade é só à noite; a habilidade não manda checar esse tipo de conflito.

**H4**
- "Peça ao usuário para pensar": já veio na entrada; não repeti a pergunta.
- Não define campo de status do obstáculo, mas H6 pede obstáculos "abertos".
- Não pede gatilho para o Plano B (acrescentei "Quando acionar"). O limite "menos de 3 de 5" é critério meu.

**H5**
- "Tarefas previstas" é ambíguo (semana ou plano): 50% contra 4,5%. Informei os dois.
- Contar tarefas ignora esforço: 80% das horas e 50% das tarefas.
- Não pergunta quanto falta nas tarefas iniciadas; o saldo de T1.2 (1h) é estimativa.
- Manda ler "Acompanhamento" sem tratar o caso de banco vazio; os campos do banco não são definidos.
- A descrição diz que "atualiza o status", a instrução 6 só entrega a lista.
- O teste de gravação relatado não era tarefa da semana 1 no plano; não sei se as 4h o incluem.

**H6**
- Depende de status "Em andamento" e "aberto" que H1 e H4 não garantem.
- Na segunda-feira, "semana seguinte" pode ser a que começa ou a próxima. Usei a que começa (15–19/02).
- Filtra só por impacto alto, ignorando probabilidade.
- A descrição contém texto sobre o desafio, que não serve a quem usa a habilidade.

## Geral
- Os bancos do Planner não têm esquema definido em um lugar; cada habilidade presume campos que a anterior pode não ter criado. É a principal fragilidade do encadeamento.
- Nada foi gravado no Notion; as habilidades foram testadas só como texto, por uma única execução, por um agente que leu as seis antes de começar.
- Não considerei feriados (o Carnaval de 2027 cai em 08–09/02, dentro da semana 1); nenhuma habilidade pede isso.
- Não houve erro de execução. Datas e dias da semana dos prazos conferidos por script; nenhuma semana passa de 6h.
