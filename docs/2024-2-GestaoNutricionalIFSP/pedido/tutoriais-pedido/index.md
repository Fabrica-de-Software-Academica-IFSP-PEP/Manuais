---
title: "Pedidos e Pagamentos — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Pedidos, Entregas e Pagamentos — Passo a Passo

## 1. Realizar um novo pedido

1. No menu lateral, clique em **Financeiro → Realizar Pedido** *(ou clique em **+ Realizar pedido** na tela de Pedidos Realizados)*.
2. Preencha os **Dados do pedido**:
   - **Data do pedido**: informe qualquer data válida (a vigência do contrato aparece abaixo apenas como informação e não bloqueia o lançamento).
   - **Fornecedor**: selecione a empresa.
   - **Contrato**: selecione o contrato desejado.
   - **Nota de empenho**: selecione um empenho ativo (em andamento).
3. Clique em **Carregar produtos**.

![Formulário para realizar novo pedido](../../img/telapedido/cadastro.png)

4. Informe a quantidade desejada para cada produto (ao menos um item com quantidade maior que zero, respeitando o saldo disponível do empenho).
5. Clique em **Revisar pedido**, confira o resumo no modal e clique em **Confirmar e salvar**.

## 2. Visualizar detalhes ou cancelar um pedido

1. Em **Financeiro → Pedidos Realizados**, clique no número do pedido (`#ID`) ou use o menu **`⋮` → Visualizar** (`/visualizarPedido/:id`).
2. A tela exibe **Informações gerais**, **Itens**, **Entregas** e **Pagamento**, além de atalhos para o empenho e para a tela de pagamento.

![Detalhes do pedido com itens e entregas](../../img/telapedido/visualizar.png)

### Como cancelar um pedido

1. Na listagem (menu **`⋮`**) ou nos detalhes do pedido, clique em **Cancelar pedido**.
2. Informe o **motivo do cancelamento** (campo obrigatório) e confirme.
3. O pedido é removido e todas as quantidades voltam imediatamente ao empenho de origem, com registro em **Auditoria**.

:::warning[Quando o cancelamento é bloqueado]
Não é possível cancelar pedidos que já possuam **qualquer entrega** registrada ou **pagamento** lançado. Se houver apenas entregas (sem pagamento), estorne primeiro as entregas.
:::

## 3. Registrar ou estornar entregas

1. Abra os detalhes do pedido (`/visualizarPedido/:id`).
2. Na seção de **Itens**, clique para **registrar entrega** no item desejado (`/registrarEntregaPedido/edit/:id`).
3. Na tela **Registrar entrega**, informe:
   - **Data da entrega**: data de **hoje ou anterior** (o sistema bloqueia datas futuras).
   - **Quantidade entregue**: informe um valor positivo — **aceita decimais com vírgula ou ponto** (ex.: `2,5`), limitado à quantidade restante do item.
4. Clique em **Salvar entrega**. O estoque do produto é atualizado automaticamente e a entrega aparece em **Entregas já registradas**.

![Tela de registro de entrega de item do pedido](../../img/telapedido/entrega.png)

:::info[Estorno e travas de entrega]
- Enquanto o pedido **não estiver pago**, você pode estornar (excluir) uma entrega listada, desde que haja saldo suficiente em estoque para a reversão.
- Quando o item atingir 100% entregue ou o pedido já estiver **pago**, o formulário de nova entrega fica bloqueado automaticamente.
:::

## 4. Lançar pagamento (entrega total ou parcial)

1. No menu lateral, clique em **Financeiro → Pagamento de Pedidos** (`/listarPedidosASerPago`).
2. Utilize a busca, o botão **Filtros** (todos, pagos, pendentes) ou o filtro por período para localizar o pedido.
3. Na linha do pedido com situação **Entregue** ou **Parcialmente entregue**, clique em **Pagar**.

![Listagem de pagamento de pedidos](../../img/telapedido/pagamentos.png)

4. No modal **Confirmar pagamento**:
   - Revise os dados do pedido, a relação **Qtd. entregue / pedida** e o **Valor entregue a pagar** (sempre calculado sobre o que foi efetivamente entregue).
   - Selecione a **Data do pagamento** (**hoje ou uma data anterior**; datas futuras são bloqueadas).
   - Se a entrega for **parcial**, o modal exibirá o aviso indicando exatamente quantas unidades não entregues **voltarão automaticamente ao empenho**.

![Modal de confirmação de pagamento com data selecionável e aviso de entrega parcial](../../img/telapedido/modal-pagamento.png)

5. Clique em **Confirmar pagamento**.

:::warning[Atenção]
O lançamento de pagamento **não pode ser revertido**. Após confirmar, o botão da linha passa a exibir **Comprovante**.
:::

## 5. Relatório de pagamentos

Na tela **Pagamento de Pedidos**, clique em **Relatório de pagamentos de hoje** (canto superior direito) para gerar o relatório das liquidações registradas no dia atual.
