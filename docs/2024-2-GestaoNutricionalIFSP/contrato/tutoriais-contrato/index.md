---
title: "Contratos — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Contratos — Passo a Passo

**Localização**: Menu lateral → **Fornecimento** → **Contratos** (`/contratos`)

## Pré-requisitos

Antes de cadastrar um contrato, certifique-se de ter:

1. O **fornecedor** cadastrado ([Fornecedores](../../fornecedor/tutoriais-fornecedor/index.md)).
2. Os **produtos** cadastrados ([Produtos e Estoque](../../produto/tutoriais-produto/index.md)) — também é possível criar um produto rapidamente a partir da tela de aditivo.

## 1. Cadastrar um novo contrato

1. Acesse **Fornecimento → Contratos**.
2. Clique no botão **Novo Contrato**.
3. Preencha os dados gerais:
   - **Número do Contrato** (deve ser único no sistema).
   - **Fornecedor** (selecione na lista).
   - **Data de Início** e **Data de Término** da vigência (`data_fim` deve ser igual ou posterior a `data_inicio`).
4. Adicione os **produtos contratados**, informando quantidade, valor unitário e dados complementares (item, CATMAT, marca, quando aplicável). O **valor total** é calculado automaticamente.

![Formulário de cadastro de contrato](../../img/telacontrato/cadastro.png)

5. Revise o resumo e clique em **Salvar Contrato**.

## 2. Visualizar detalhes e exportar PDF

1. Na listagem de contratos, abra o menu **`⋮`** e clique em **Visualizar** (ou clique no contrato).
2. Navegue entre as abas **Visão Geral**, **Produtos Contratados**, **Notas de Empenho** e **Histórico de Aditivos**.
3. Para gerar o documento em PDF do contrato, clique em **Exportar PDF** no topo da página.
4. Para emitir um empenho diretamente vinculado a este contrato, clique em **+ Novo Empenho** *(habilitado enquanto houver saldo disponível maior que `R$ 0,00`)*.

![Visualização detalhada de contrato](../../img/telacontrato/visualizar.png)

## 3. Aditar um contrato (Termo Aditivo `+25%`)

Na edição de contrato (`/contratos/aditar/:id`), você pode prorrogar a vigência, incluir novos produtos ou ajustar quantidades (acréscimo/supressão):

1. Na listagem (menu **`⋮`**) ou no topo da visualização do contrato, clique em **Aditar (+25%)**.
2. Ajuste a vigência, se necessário.
3. Na tabela de itens, adicione novos produtos (ou use **Criar Produto**) e escolha o tipo e a quantidade de ajuste em cada item existente.

![Tela de aditivo de contrato](../../img/telacontrato/aditar.png)

4. Acompanhe o indicador do **Limite Legal (+25%)** no resumo do formulário.
5. Clique em **Atualizar Contrato**. A alteração ficará registrada na aba **Histórico de Aditivos**.

:::warning[Restrições ao aditar]
- O novo valor total dos produtos não pode ultrapassar **25% de acréscimo** sobre o valor inicial do contrato.
- Não é possível reduzir a quantidade de um item abaixo do total já **empenhado**, nem remover itens que já possuam empenho vinculado.
:::

## 4. Gerar relatórios de contratos

1. Na tela principal de **Contratos**, clique em **Relatório de Contratos**.
2. Escolha o tipo desejado:
   - **Relatório Geral**: inclui todos os contratos cadastrados.
   - **Contratos Ativos**: apenas contratos vigentes.
   - **Por Período**: informe **Data de Início** e **Data de Fim** para listar contratos cuja vigência esteja contida no intervalo.

## 5. Excluir um contrato

1. No menu **`⋮`** da linha do contrato, clique em **Excluir**.
2. Confirme a ação no diálogo de segurança.

:::warning[Atenção]
A exclusão é bloqueada automaticamente se qualquer produto do contrato já estiver vinculado a um **empenho**.
:::
