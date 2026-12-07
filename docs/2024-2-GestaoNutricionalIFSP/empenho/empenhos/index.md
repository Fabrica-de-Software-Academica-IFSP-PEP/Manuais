---
title: "Empenhos — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Empenhos

**Localização**: Menu lateral → **Fornecimento** → **Empenhos** (`/compras`)

## Visão Geral

O módulo de **Empenhos** controla as notas de empenho e **reforços orçamentários** vinculados aos [Contratos](../../contrato/contratos/index.md). Os empenhos reservam quantidades e valores do contrato que serão consumidos pelos [Pedidos](../../pedido/pedidos/index.md).

![Listagem de empenhos e reforços](../../img/telaempenho/telaempenhos.png)

## Estrutura da Tela

### Ações principais

- **+ Cadastrar Empenho**: abre o formulário de emissão de uma nova nota de empenho (`/RealizarCompraProdutos`).
- **Campo de pesquisa**: filtra empenhos em tempo real por nota de empenho, fornecedor ou contrato.
- **Expansão de reforços**: empenhos com reforços vinculados exibem as linhas filhas logo abaixo da nota original (`Empenho Original` → `Reforço`).

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **NOTA DE EMPENHO** | Número da nota no padrão `AAAANEXXXXXX` (com rótulo de *Empenho Original* ou *Reforço*) |
| **FORNECEDOR** | Empresa vinculada ao contrato |
| **CONTRATO** | Número do contrato de origem |
| **VALOR** | Valor total do empenho ou reforço |
| **DATA** | Data registrada para o empenho |
| **SITUAÇÃO** | **Em andamento** ou **Encerrado** (com destaque quando 100% consumido) |
| **AÇÕES** | Menu consolidado (`⋮`) para visualizar, editar, reforçar, encerrar ou excluir |

## Conceitos Principais

### Empenho Original e Reforço Orçamentário

- **Empenho Original**: nota inicial emitida para um contrato, com número único no formato **`AAAA` + `NE` + `6 dígitos`** (ex.: `2026NE000001`). Na criação e na edição, tanto o **ano (`AAAA`)** quanto o **sequencial (`000001`)** são editáveis.
- **Reforço**: acréscimo posterior de itens/quantidades vinculado a um empenho **em andamento**. O reforço herda o número da nota e o contrato do empenho pai e soma-se ao saldo disponível para pedidos (consumido em ordem **FIFO**, da data mais antiga para a mais recente).

### Encerramento de Empenho (em cascata)

Encerrar um empenho fecha **o empenho original e todos os seus reforços vinculados** (`status = Encerrado`) de forma irreversível, truncando cada item para a quantidade efetivamente pedida:

- **Quando há saldo restante (maior que `R$ 0,00`)**, você escolhe entre duas opções:
  1. **Transferir saldo para um novo empenho**: cria automaticamente uma nova nota de empenho (`AAAANEXXXXXX`) com o saldo consolidado não consumido.
  2. **Encerrar e devolver saldo ao contrato**: anula a sobra sem criar nova nota; quantidades e valores não utilizados retornam imediatamente ao saldo disponível do contrato.
- **Quando o empenho já está 100% consumido (saldo `R$ 0,00`)**: o encerramento altera apenas a situação para **Encerrado**, **sem exigir número de nova nota**.

## Regras de Negócio e Validações

- **Contratos disponíveis**: **todos** os fornecedores e contratos cadastrados são listados para emissão de empenho (inclusive fora da vigência atual, permitindo lançamentos retroativos). A vigência do contrato é exibida apenas como referência informativa.
- **Data do empenho livre**: tanto na criação quanto na edição, o seletor de data permite escolher datas dentro ou fora da vigência do contrato.
- **Formato e unicidade da nota**: segue obrigatoriamente `/^\d{4}NE\d{6}$/` e não pode repetir uma nota já existente no sistema.
- **Limites de saldo**: as quantidades e o valor total (recalculado no servidor) não podem ultrapassar o saldo físico por item nem o saldo financeiro disponível do contrato.
- **Empenho encerrado é somente leitura**: após encerrado, não pode ser editado, reforçado, encerrado novamente nem receber novos pedidos.
- **Edição com vínculos**: não é permitido trocar o contrato se houver pedidos ou reforços vinculados, nem remover item com pedido ou reduzir a quantidade abaixo do total já pedido.
- **Exclusão protegida**: um empenho ou reforço não pode ser excluído se houver qualquer pedido vinculado a ele.

:::tip[Guia prático]
Veja as telas e instruções detalhadas em [Empenhos — Passo a Passo](../tutoriais-empenho/index.md).
:::
