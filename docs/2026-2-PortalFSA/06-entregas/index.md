---
title: "Entregas"
---

# Entregas

**Localização**: Projetos → abrir o projeto → aba **Entregas**

* * *

## Visão geral

Cada atividade do processo define **artefatos de saída**: documento de visão, código-fonte, relatório, e assim por diante. Na aba Entregas a equipe envia cada artefato como uma **versão**, e o orientador **aprova** ou **pede ajustes**, com um parecer. Cada envio vira uma versão nova; as anteriores ficam guardadas.

[![Aba Entregas](../img/entregas/aba-entregas.png)](../img/entregas/aba-entregas.png)

No topo, uma frase resume a edição (por exemplo, "1 de 6 aprovadas. 1 espera seu parecer.") e o botão **Revisar pendente** leva direto ao que aguarda parecer. Os artefatos aparecem em grupos:

| Grupo | O que reúne |
|---|---|
| **Em revisão** | Versões aguardando parecer e versões devolvidas para ajuste. |
| **A entregar** | Artefatos que a equipe ainda não enviou. |
| **Aprovadas** | Artefatos com a última versão aprovada. |
| **Acompanhados no portal** | Product Backlog, Sprint Backlog, Relatório da Sprint e Manual do Usuário: a equipe mantém no próprio portal, e aqui aparece como está agora. |
| **Dispensadas nesta edição** | Artefatos que o orientador dispensou, com o motivo. |
| **Não são entregas** | Estados, marcos e decisões do processo. Aparecem nas atividades e não são cobrados. |

À direita, dá para ver só um processo.

## Como enviar uma versão (equipe)

1.  Localize o artefato em **A entregar** e clique em **Enviar**.

    [![Botão Enviar](../img/entregas/enviar-versao-botao.png)](../img/entregas/enviar-versao-botao.png)

2.  Escolha **Arquivo** e selecione o arquivo, ou escolha **Link** e cole o endereço do documento ou do repositório (começando com `http://` ou `https://`).
3.  Se quiser, escreva um **Comentário** sobre o que mudou nesta versão.

    [![Janela de envio](../img/entregas/enviar-versao.png)](../img/entregas/enviar-versao.png)

4.  Confirme. A versão aparece para o orientador em **Em revisão**.

Quando o orientador pede ajustes, o botão vira **Enviar versão corrigida** e a janela traz o campo **O que foi corrigido**: escreva uma linha por item, para o orientador conferir mais rápido.

## Artefatos acompanhados no portal

O Product Backlog, o Sprint Backlog e o Relatório da Sprint não são enviados como arquivo: a equipe os mantém na aba **Planejamento**. Ao entregar, o portal gera o documento no modelo da fábrica (.docx) e guarda essa cópia com a versão, que pode ser baixada em **Baixar cópia (.docx)**.

O Manual do Usuário é entregue apontando para a pasta vinculada no repositório de manuais (capítulo *Manuais do projeto*). Essa entrega mostra sempre o conteúdo atual do GitHub: o portal não guarda uma cópia congelada do manual.

## Como avaliar uma entrega (orientador ou professor da disciplina)

1.  Clique em **Revisar pendente**, ou procure o artefato em **Em revisão**.
2.  Em cada versão, clique em **Ler aqui** para ver o arquivo sem baixar, em **Baixar** ou em **Abrir link**, se a versão é um link.
3.  Clique em **Aprovar** ou em **Pedir ajustes**.

    [![Botões Aprovar e Pedir ajustes](../img/entregas/avaliar-botoes.png)](../img/entregas/avaliar-botoes.png)

4.  Escreva o parecer (opcional ao aprovar). Ao pedir ajustes, use **+ Item a corrigir** para listar cada correção: a equipe vê a lista quando for reenviar.

    [![Pedir ajustes](../img/entregas/pedir-ajustes.png)](../img/entregas/pedir-ajustes.png)

5.  Confirme. A equipe recebe uma notificação.

⚠️ **Importante**: para pedir ajustes o parecer é obrigatório. Devolver sem dizer o motivo deixa a equipe adivinhando o que corrigir. Para mudar um parecer já dado, use **Rever parecer**.

## Versão vigente

Numa versão aprovada, o orientador, o professor da disciplina ou a coordenação podem clicar em **Marcar como versão vigente**: ela passa a ser a **Versão vigente** do projeto para as próximas turmas, que a encontram como ponto de partida. **Remover marca de vigente** desfaz.

## Como dispensar um artefato (orientador, professor da disciplina ou coordenação)

Quando um artefato não faz sentido nesta edição (por exemplo, nenhuma tela nova no semestre):

1.  No artefato, clique em **Dispensar** (ou em **Dispensar nesta edição**).
2.  Escreva o motivo, que a equipe vai ler, e confirme.

O artefato vai para **Dispensadas nesta edição**, com o motivo, e deixa de ser cobrado. **Desfazer** volta o artefato para **A entregar**. Um artefato com versão aguardando parecer ou aprovada não pode ser dispensado: avalie a versão antes.

## Como publicar no acervo

Uma versão aprovada pode virar **objeto de conhecimento**, para as próximas turmas aproveitarem.

1.  Na versão aprovada, clique em **Publicar no acervo**.
2.  Confira o **Título**, escreva um **Resumo** e escolha as **Áreas de conhecimento**.
3.  Confirme. A versão passa a mostrar **Ver no acervo**.

[![Ver no acervo](../img/entregas/publicar-no-acervo.png)](../img/entregas/publicar-no-acervo.png)

Publicam a equipe, os orientadores e o professor da disciplina. Cada versão é publicada uma única vez.

💡 **Dica**: numa edição encerrada, as entregas ficam para consulta e não recebem versão nova.
