---
title: "Produtos e Estoque — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Produtos e Estoque

**Localização**: Menu lateral → **Fornecimento** → **Produtos em Estoque** (`/listarProdutosEstoque`)

## Visão Geral

O módulo de **Produtos e Estoque** controla os insumos adquiridos via [Contratos](../../contrato/contratos/index.md) e [Pedidos](../../pedido/pedidos/index.md), acompanhando o saldo atual disponível, entradas automáticas por recebimento e saídas manuais para produção (**Utilização de produtos**).

![Listagem de produtos em estoque](../../img/telaproduto/telaprodutos.png)

## Estrutura da Tela

### Ações principais

- **Utilização de produtos**: abre o histórico completo de saídas registradas (`/utilizacaoProdutosList`).
- **Cadastrar Produto**: cadastra um novo item no catálogo de estoque.
- **Buscar produto...**: pesquisa em tempo real na listagem.
- **Filtrar**: permite alternar entre **Todos os produtos**, **Produtos esgotados** (quantidade igual a `0`) e **Estoque baixo** (menos de `10` unidades).
- **Relatórios**: gera relatórios em PDF de **Saídas por período**, **Entradas por período** e **Produtos em estoque**.

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **NOME DO PRODUTO** | Nome cadastrado do insumo |
| **QUANTIDADE** | Saldo atual em estoque com unidade de medida (destaque em vermelho quando zerado) |
| **ÚLTIMA SAÍDA** | Data da última retirada registrada |
| **QTD. SAÍDA** | Quantidade da última saída |
| **AÇÕES** | Menu consolidado (`⋮`) para registrar saída, editar ou excluir |

## Movimentação Automática de Estoque

- **Entradas**: somadas automaticamente sempre que uma entrega é registrada em [Pedidos](../../pedido/tutoriais-pedido/index.md) (suporta quantidades decimais). Se uma entrega for estornada, o sistema subtrai o valor do estoque.
- **Saídas (Utilização)**: subtraídas imediatamente ao registrar uma saída na tela de produtos. Editar ou excluir uma saída recalcula/estorna o estoque automaticamente.

## Regras e Validações

- **Estoque não negativo**: o sistema bloqueia cadastrar/editar produto com quantidade menor que `0`.
- **Limite de saída**: não é permitido registrar ou editar uma saída com quantidade maior que o estoque disponível no momento.
- **Data de saída**: aceita qualquer data válida (sem trava de passado/futuro).
- **Filtros de relatório**: a data final não pode ser anterior à data inicial.
- **Exclusão protegida**: produtos vinculados a contratos/pedidos não podem ser excluídos.

:::tip[Guia prático]
Veja o passo a passo completo em [Produtos e Estoque — Passo a Passo](../tutoriais-produto/index.md).
:::
