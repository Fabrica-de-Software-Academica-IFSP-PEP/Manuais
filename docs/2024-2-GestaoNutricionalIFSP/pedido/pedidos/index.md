---
title: "Pedidos e Pagamentos — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Pedidos, Entregas e Pagamentos

**Localização**: Menu lateral → **Financeiro** → **Pedidos Realizados** (`/listarPedidosRealizados`), **Realizar Pedido** (`/cadastrarPedidos`) e **Pagamento de Pedidos** (`/listarPedidosASerPago`)

## Visão Geral

O módulo **Financeiro** concentra todo o ciclo operacional de aquisição a partir dos [Empenhos](../../empenho/empenhos/index.md): emissão de **pedidos**, registro de **entregas** (com entrada automática no [estoque](../../produto/produtos/index.md)) e lançamento de **pagamentos** (com suporte a pagamento de entregas parciais e data retroativa).

![Listagem de pedidos realizados](../../img/telapedido/telapedidos.png)

## Telas do Módulo

### 1. Pedidos Realizados

**Rota**: `/listarPedidosRealizados`

| Coluna | Descrição |
| :--- | :--- |
| **PEDIDO** | Número sequencial (`#ID`) e data do pedido |
| **FORNECEDOR** | Empresa destinatária |
| **CONTRATO** | Número do contrato vinculado |
| **EMPENHO** | Nota de empenho consumida |
| **ITENS** | Quantidade de itens no pedido |
| **SITUAÇÃO** | **Aguardando entrega**, **Parcialmente entregue**, **Entregue** ou **Finalizado** (pago) |
| **AÇÕES** | Menu consolidado (`⋮`) para visualizar detalhes, registrar entregas ou cancelar |

Permite busca em tempo real e botão **Filtros** (por status e período de datas).

### 2. Pagamento de Pedidos

**Rota**: `/listarPedidosASerPago`

Exibe cartões de resumo (**A pagar**, **Pagos hoje** e **Aguardando entrega**), filtros por situação/período, emissão de **Relatório de pagamentos de hoje** e tabela com ações **Pagar** e **Comprovante**.

![Listagem de pagamento de pedidos](../../img/telapedido/pagamentos.png)

| Coluna | Descrição |
| :--- | :--- |
| **PEDIDO** | Número e data do pedido |
| **FORNECEDOR** | Empresa contratada |
| **CONTRATO** | Número do contrato |
| **EMPENHO** | Nota de empenho vinculada |
| **ITENS** | Total entregue / itens |
| **VALOR** | Valor calculado com base na **quantidade efetivamente entregue** |
| **SITUAÇÃO** | **Entregue**, **Parcialmente entregue** ou **Pago** |
| **AÇÃO** | **Pagar** (para pedidos com entrega registrada) ou **Comprovante** (para pedidos pagos) |

## Regras de Negócio

### Pedidos

- **Empenho ativo obrigatório**: não é possível criar pedidos em empenhos **encerrados** ou **cancelados**.
- **Data do pedido livre**: a data pode estar dentro ou fora da vigência do contrato (exige apenas formato válido no calendário). A vigência é exibida na tela apenas como referência.
- **Consumo de saldo (FIFO)**: as quantidades pedidas consomem o saldo disponível consolidado do empenho (nota original + reforços ativos), começando pela origem de data mais antiga.
- **Sem edição direta**: após criado, o pedido não possui edição direta. Se ainda não houver entregas nem pagamento, ele pode ser **cancelado com justificativa (motivo)** — o saldo é 100% devolvido ao empenho e a ação fica registrada em [Auditoria](../../perfis-usuario/tutoriais-usuarios/index.md).

### Entregas (Recebimento)

- **Quantidades decimais**: aceita até **2 casas decimais** (ex.: `2,5 kg` ou `1,75 L`), sem ultrapassar a quantidade restante do item.
- **Entregas múltiplas**: um mesmo item pode ser recebido em várias entregas parciais.
- **Data da entrega**: permite a **data de hoje ou datas anteriores**; **datas futuras são bloqueadas** (fuso `America/Sao_Paulo`).
- **Atualização de estoque**: cada entrega soma automaticamente a quantidade ao estoque do produto.
- **Estorno de entrega**: é possível excluir uma entrega enquanto o pedido **não estiver pago**, desde que o estoque atual do produto seja suficiente para descontar a quantidade estornada.

### Pagamentos

- **Entrega total ou parcial**: qualquer pedido com ao menos uma entrega registrada (`total entregue > 0`) pode ser pago.
- **Estorno automático em pagamento parcial**: ao pagar um pedido **parcialmente entregue**, o valor cobrado considera **somente o que foi entregue**, e o **saldo não entregue volta automaticamente ao empenho**, com registro na auditoria (`PAGAMENTO_PARCIAL_ESTORNO_SALDO`).
- **Data do pagamento**: pode ser escolhida no modal de confirmação (**hoje ou qualquer data anterior**); **datas futuras são bloqueadas**.
- **Irreversível**: após pago, o pedido passa a **Finalizado / Pago** e não aceita novas entregas, estorno de entregas nem cancelamento do pagamento.

:::tip[Guia prático]
Siga todas as etapas ilustradas em [Pedidos e Pagamentos — Passo a Passo](../tutoriais-pedido/index.md).
:::
