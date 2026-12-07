---
title: "Produtos e Estoque — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Produtos e Estoque — Passo a Passo

**Localização**: Menu lateral → **Fornecimento** → **Produtos em Estoque** (`/listarProdutosEstoque`)

## 1. Cadastrar um novo produto

1. Acesse **Fornecimento → Produtos em Estoque**.
2. Clique em **+ Cadastrar Produto**.
3. Informe os dados do produto (nome, unidade de medida, marca e quantidade inicial em estoque — deve ser maior ou igual a `0`).

![Formulário de cadastro de produto](../../img/telaproduto/cadastro.png)

4. Clique em **Cadastrar Produto** para salvar.

## 2. Editar ou excluir um produto

1. Localize o item na tabela usando o campo **Buscar produto...**.
2. Abra o menu **`⋮`** na coluna **Ações** e escolha **Editar** ou **Excluir**.
3. Ao excluir, confirme no diálogo apresentado.

:::warning[Atenção]
Produtos vinculados a contratos ou pedidos não podem ser excluídos.
:::

## 3. Registrar saída (utilização) de produto

1. Na listagem **Produtos Cadastrados**, clique no menu **`⋮`** da linha do produto desejado e selecione a opção de **Registrar saída / utilização**.
2. No modal **Registrar Utilização**, informe:
   - **Quantidade a Utilizar** (não pode ultrapassar a *Quantidade em Estoque* exibida).
   - **Data de Saída** (qualquer data válida).

![Modal de registro de saída de produto](../../img/telaproduto/modalsaida.png)

3. Clique em **Registrar**. O saldo em estoque é descontado imediatamente.

## 4. Consultar, editar ou excluir saídas registradas

1. Na tela de produtos, clique no botão **Utilização de produtos** no canto superior direito (`/utilizacaoProdutosList`).

![Histórico de utilização dos produtos](../../img/telaproduto/utilizacao.png)

2. Use a busca por nome do produto e os campos de data (**Filtrar** / **Limpar**) para consultar um período específico (a data final não pode ser anterior à data inicial).
3. Pelo menu **`⋮`** de cada registro de saída, você pode:
   - **Editar**: altera quantidade e/ou data. O sistema devolve a quantidade anterior, valida se há saldo suficiente para a nova quantidade e recalcula o estoque automaticamente.
   - **Excluir**: remove o registro e **estorna automaticamente** a quantidade de volta para o estoque.

## 5. Filtros de estoque e relatórios

Na tela principal (**Produtos Cadastrados**):

- **Filtrar**:
  - **Todos os produtos**: exibição completa.
  - **Produtos esgotados**: saldo igual a `0`.
  - **Estoque baixo**: saldo inferior a `10` unidades.
- **Relatórios**:
  - **Relatório de saídas**: informe data inicial e data final do período.
  - **Relatório de entradas**: informe data inicial e data final do período.
  - **Produtos em estoque**: lista os saldos atuais disponíveis.
