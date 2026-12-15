---
title: "Empenhos — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Empenhos — Passo a Passo

**Localização**: Menu lateral → **Fornecimento** → **Empenhos** (`/compras`)

## Pré-requisitos

Antes de emitir um empenho, verifique se o **fornecedor**, os **produtos** e o **contrato** (com saldo disponível) já estão cadastrados.

## 1. Cadastrar um novo empenho

1. Acesse **Fornecimento → Empenhos** e clique em **+ Cadastrar Empenho** *(ou clique em **+ Novo Empenho** diretamente na tela de visualização de um contrato)*.
2. Preencha os campos do card **Informações do Empenho**:
   - **Data do Empenho**: informe qualquer data desejada (não há trava pela vigência do contrato; o período contratual aparece abaixo apenas como referência).
   - **Fornecedor**: todos os fornecedores com contrato cadastrado ficam disponíveis.
   - **Contrato**: selecione o contrato desejado.
   - **Número do Empenho**: informe o **ano (4 dígitos editáveis)** e o **sequencial (até 6 dígitos, completado com zeros à esquerda ao salvar)**, formando `AAAANEXXXXXX` (ex.: `2026NE000001` ou `2025NE000042`).

![Tela de cadastro de novo empenho com ano editável](../../img/telaempenho/cadastro.png)

3. Na tabela **Produtos Contratados**, informe as quantidades a empenhar em cada item (o sistema exibe o saldo físico disponível e atualiza o **Saldo Restante do Contrato** em tempo real).
4. Clique em **Salvar Empenho**.

## 2. Visualizar detalhes e gerar PDF

1. Na listagem de empenhos, abra o menu **`⋮`** e clique em **Visualizar** (`/comprasView/:id`).
2. A página mostra dados gerais, resumo financeiro, itens do empenho, **reforços vinculados** e permite exportar o relatório em **PDF**.

![Visualização detalhada do empenho](../../img/telaempenho/visualizar.png)

## 3. Editar um empenho

1. No menu **`⋮`** de um empenho **Em andamento**, clique em **Editar** (`/comprasEdit/:id`).
2. Ajuste número da nota (`AAAA` + `NE` + `6 dígitos`), data do empenho ou quantidades dos itens.

![Tela de edição de empenho](../../img/telaempenho/editar.png)

3. Clique em **Salvar** para aplicar as alterações.

:::info[Travas de integridade na edição]
- Empenhos **Encerrados** ficam em modo somente leitura.
- A troca de **contrato** é bloqueada caso já existam **pedidos** ou **reforços** vinculados.
- Não é possível remover um produto que possua pedidos nem reduzir sua quantidade abaixo do total já pedido.
:::

## 4. Adicionar um reforço orçamentário

1. No menu **`⋮`** de um empenho **Em andamento**, clique na opção de **Reforço** (`/compras/:id/reforco`).
2. O fornecedor, o contrato e a **Nota Vinculada (Pai)** vêm preenchidos automaticamente.
3. Informe a **Data** e as quantidades adicionais para os produtos (respeitando os saldos físico e financeiro do contrato).

![Tela de cadastro de reforço orçamentário](../../img/telaempenho/reforco.png)

4. Clique em **Salvar** para registrar o reforço.

## 5. Encerrar um empenho

1. Na listagem (menu **`⋮`**) ou na visualização de um empenho **Em andamento**, clique em **Encerrar**.
2. O modal **Encerrar Empenho** calcula automaticamente o saldo remanescente somando o **empenho original** e os **reforços ativos**.

### Cenário A — Transferir saldo restante para um novo empenho

1. Mantenha selecionada a opção **Transferir saldo para um novo empenho**.
2. Confira os produtos e saldos listados na tabela de migração.
3. Informe o **Número do Novo Empenho** (`AAAA` + `NE` + `6 dígitos`, diferente da nota atual e de outras já cadastradas) e a **Data do Encerramento**.
4. Clique em **Confirmar Encerramento**. O empenho atual (e seus reforços) serão fechados com o valor executado e um novo empenho será criado com a sobra.

![Modal de encerramento com transferência de saldo](../../img/telaempenho/encerrar-transferir.png)

### Cenário B — Encerrar e devolver saldo ao contrato

1. Selecione a opção **Encerrar e devolver saldo ao contrato**.
2. O campo de nova nota é ocultado automaticamente e a tabela exibe os saldos que voltarão ao contrato.
3. Informe a **Data do Encerramento** e clique em **Encerrar e Devolver Saldo**.
4. Nenhum novo empenho será criado — quantidades e valor não consumidos voltam imediatamente ao saldo disponível do contrato.

![Modal de encerramento devolvendo saldo ao contrato](../../img/telaempenho/encerrar-devolver.png)

### Cenário C — Empenho 100% consumido (saldo `R$ 0,00`)

1. Quando não houver saldo restante, o modal informa que o empenho já foi totalmente consumido e **não solicita nova nota**.
2. Informe apenas a **Data do Encerramento** e clique em **Confirmar Encerramento**.

:::warning[Operação irreversível]
Após encerrado, um empenho não pode ser reaberto, editado, reforçado nem usado em novos pedidos.
:::

## 6. Excluir um empenho ou reforço

1. Abra o menu **`⋮`** na linha desejada e clique em **Excluir**.
2. Confirme a exclusão no diálogo.

:::warning[Atenção]
A exclusão será bloqueada se houver qualquer **pedido** vinculado ao empenho ou aos seus reforços.
:::
