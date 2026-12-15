---
title: "Planejamento: backlog e sprints"
---

# Planejamento: backlog e sprints

**Localização**: Projetos → abrir o projeto → aba **Planejamento**

* * *

## Visão geral

A aba Planejamento tem duas partes, escolhidas no topo:

*   **Sprints**: os ciclos curtos de trabalho, cada um com os itens do backlog escolhidos para ele, acompanhados num quadro Kanban.
*   **Product Backlog**: a lista de tudo o que o sistema precisa ganhar ou corrigir, em ordem de prioridade.

O seletor **Sprints | Product Backlog** aparece sempre, mesmo antes da primeira sprint. Sprints são opcionais: uma edição que não trabalha com elas usa só o backlog, as atividades e as entregas.

## Product Backlog

[![Product Backlog](../img/planejamento/product-backlog.png)](../img/planejamento/product-backlog.png)

Cada item mostra o número, o título, a descrição, o **tipo de manutenção**, as escalas de **prioridade**, **impacto** e **esforço**, o responsável e o andamento (por exemplo, "em andamento na sprint 4"). A situação aparece à direita do título.

Os filtros **Todos**, **Não iniciado**, **Em andamento** e **Entregue** separam os itens. O link **Product Backlog no modelo da fábrica** gera o documento oficial.

### Como cadastrar um item

1.  Clique em **Novo item**.

    [![Botão Novo item](../img/planejamento/novo-item-botao.png)](../img/planejamento/novo-item-botao.png)

2.  Preencha:

    *   **Título**: curto, como "Agendamento de banca".
    *   **Descrição**: de preferência no formato "Como [quem], quero [o quê], para que [por quê]".
    *   **Tipo de manutenção**.
    *   **Prioridade**, **Impacto** e **Custo de esforço**, de 1 a 5.
    *   **Responsável** e **Sprint** (opcionais). Sem sprint, o item fica no backlog.

    [![Janela Novo item](../img/planejamento/novo-item.png)](../img/planejamento/novo-item.png)

3.  Clique em **Salvar**.

Os botões de cada item permitem **Marcar como entregue**, **Editar** e **Remover**.

### Como trazer itens da edição anterior

Quando a edição anterior deixou itens em aberto, um aviso aparece acima da lista. Clique em **Ver e escolher**, marque os itens que a turma vai assumir e confirme. Os itens trazidos ganham o selo "importado de".

[![Itens da edição anterior](../img/planejamento/edicao-anterior.png)](../img/planejamento/edicao-anterior.png)

### Como importar o Product Backlog de um arquivo

Se a equipe já tem o Product Backlog no repositório (Markdown, `.md`) ou no modelo da fábrica (Word, `.docx`), não precisa digitar item por item.

1.  Clique em **Importar arquivo**, ao lado de **Novo item**.

    [![Botão Importar arquivo](../img/planejamento/importar-arquivo-botao.png)](../img/planejamento/importar-arquivo-botao.png)

2.  Escolha o arquivo. Ele precisa ter a tabela com as colunas **Atividades**, **Tipo de Manutenção**, **Prioridade**, **Impacto** e **Custo de Esforço**, como no modelo da fábrica.
3.  Confira o que o portal entendeu de cada linha: tipo, prioridade (P), impacto (I) e esforço (E). Linhas com ✅ em **Status** entram como entregues. Linhas com problema (um tipo desconhecido ou uma nota fora de 1 a 5) aparecem em vermelho e não entram.

    [![Importar Product Backlog](../img/planejamento/importar-backlog.png)](../img/planejamento/importar-backlog.png)

4.  Para corrigir uma linha antes de importar, clique no **lápis** dela: dá para mudar o título, a descrição, o tipo, as notas e se já foi entregue. Uma linha com problema corrigida passa a entrar.
5.  Clique em **Importar**. Cada linha vira um item novo, numerado depois dos que já existem. Nada é gravado antes desse clique.

O que já está no backlog da edição (ou se repete no próprio arquivo) aparece marcado como **Não entra** e não é importado de novo: dá para importar o mesmo arquivo outra vez sem duplicar os itens.

💡 **Dica**: texto longo (uma história de usuário inteira) vira um título resumido, e o texto completo fica na descrição do item.

## Sprints

[![Sprints](../img/planejamento/sprints.png)](../img/planejamento/sprints.png)

No topo fica a **trilha de sprints**: um cartão por sprint, com o número e as datas. Clique num cartão para ver a sprint abaixo. Sem nenhuma sprint, a aba mostra só o botão **Nova sprint**.

### Como cadastrar uma sprint

1.  Clique em **Nova sprint**.

    [![Botão Nova sprint](../img/planejamento/nova-sprint-botao.png)](../img/planejamento/nova-sprint-botao.png)

2.  Preencha o **Início** e o **Fim previsto**. O **Objetivo** é opcional: quando fica em branco, não aparece na sprint nem nos documentos.
3.  Marque os **itens do backlog** que entram na sprint. Se faltar algum, use **+ Cadastrar item no backlog**. Em cada item marcado, escolha o **Responsável**: é o nome que sai no Sprint Backlog.
4.  Se quiser, escolha as **atividades do processo em foco** e as **ferramentas** que a equipe vai usar.
5.  Clique em **Salvar**.

💡 **Dica**: cadastre a próxima sprint quando a atual estiver terminando, com o que a revisão mostrou. Sprint planejada com meses de antecedência vira cronograma desatualizado.

### Acompanhar a sprint

A sprint escolhida mostra as datas (com o dia do calendário e quantos faltam), o objetivo, quando houver, e quantos itens já foram concluídos. Abaixo vem o **quadro Kanban** dos itens do backlog da sprint, em três colunas: **Não iniciado**, **Em andamento** e **Concluído**.

[![Sprint aberta](../img/planejamento/quadro-da-sprint.png)](../img/planejamento/quadro-da-sprint.png)

Cada cartão do quadro mostra o número do item, o tipo de manutenção, o responsável e a descrição. Para mover um item:

*   **Iniciar →**: de Não iniciado para Em andamento;
*   **Concluir**: de Em andamento para Concluído (o item passa a contar como entregue no backlog);
*   **← Voltar**: devolve o item para a coluna anterior.

Mexem no quadro a equipe, os orientadores e o professor da disciplina. Numa sprint encerrada, o quadro fica congelado.

*   **Planejar** abre o planejamento para mudar objetivo, datas, itens e ferramentas.

    [![Planejar a sprint](../img/planejamento/planejar-sprint.png)](../img/planejamento/planejar-sprint.png)

### Como encerrar uma sprint

A sprint não se encerra sozinha quando a data passa: quem encerra é a revisão. Se o fim previsto já passou, um aviso lembra disso.

1.  Clique em **Encerrar**.
2.  Escreva **O que a revisão mostrou**: o que ficou pronto, o que o cliente disse, o que mudou.
3.  Se quiser, complete o relatório: **Conclusão**, **Autores do relatório** e uma observação para cada item do backlog.

    [![Encerrar a sprint](../img/planejamento/encerrar-sprint.png)](../img/planejamento/encerrar-sprint.png)

4.  Confirme.

Depois de encerrada, a sprint mostra **Reabrir** e **Editar relatório**:

*   **Reabrir** desfaz o encerramento: os itens voltam a não estar entregues e o planejamento volta a poder mudar.
*   **Editar relatório** só muda o texto do relatório (o que foi entregue, a conclusão, os autores e as observações). O que foi entregue continua como estava.

### Documentos da sprint

No rodapé da sprint ficam os links do **Sprint Backlog** e do **Relatório**, no modelo da fábrica, e o botão **Excluir sprint**. Excluir não apaga os itens do backlog: eles só ficam sem sprint.

[![Documentos da sprint](../img/planejamento/documentos-da-sprint.png)](../img/planejamento/documentos-da-sprint.png)
