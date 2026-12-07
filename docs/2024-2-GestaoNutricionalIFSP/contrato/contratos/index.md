---
title: "Contratos — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Contratos

**Localização**: Menu lateral → **Fornecimento** → **Contratos** (`/contratos`)

## Visão Geral

O módulo de **Contratos** formaliza os acordos com [Fornecedores](../../fornecedor/fornecedores/index.md), definindo vigência, itens contratados, quantidades e valores unitários. Ele centraliza o cálculo de saldo disponível, o histórico de [Empenhos](../../empenho/empenhos/index.md) e os **Termos Aditivos (com limite legal de +25%)**.

![Listagem de contratos](../../img/telacontrato/telacontratos.png)

## Estrutura da Tela

### Ações principais

- **Novo Contrato**: abre a tela de cadastro de contrato e seus produtos (`/contratos/create`).
- **Relatório de Contratos**: gera relatórios em PDF (geral, apenas vigentes ou por intervalo de vigência).
- **Campo de pesquisa**: filtra contratos por número ou fornecedor.

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **FORNECEDOR** | Empresa contratada |
| **Nº CONTRATO** | Número identificador único do contrato |
| **VALOR TOTAL** | Soma automática dos produtos contratados |
| **SALDO DISP.** | Valor ainda disponível para emissão de empenhos/reforços |
| **SITUAÇÃO** | Estado do saldo e vigência do contrato |
| **VIGÊNCIA** | Período inicial e final do contrato |
| **AÇÕES** | Menu consolidado (`⋮`) para visualizar, aditar (+25%) ou excluir |

## Hub Detalhado do Contrato

Ao visualizar um contrato (`/contratos/view/:id`), o sistema exibe um painel completo com:

- **Cartões de resumo**: *Valor Contratado*, *Total Empenhado*, *Saldo Disponível* e *Vigência*.
- **Barra de execução orçamentária**: percentual já empenhado em relação ao valor total.
- **Ações no topo**: **Exportar PDF**, **Aditar (+25%)** e **+ Novo Empenho** (desabilitado automaticamente quando o saldo disponível for `R$ 0,00`).
- **Quatro abas organizadas**:
  1. **Visão Geral** (dados do fornecedor, parâmetros contratuais e empenhos emitidos)
  2. **Produtos Contratados**
  3. **Notas de Empenho**
  4. **Histórico de Aditivos**

![Hub de visualização do contrato](../../img/telacontrato/visualizar.png)

## Regras de Negócio e Validações

- **Número único**: não é permitido cadastrar dois contratos com o mesmo `numero_contrato`.
- **Vigência**: a data de término não pode ser anterior à data de início (`data_fim >= data_inicio`). A data de início é livre.
- **Valor calculado pelos itens**: o valor total e o valor inicial do contrato são calculados automaticamente pela soma de `quantidade × valor unitário` dos produtos.
- **Limite legal de aditivo (`+25%`)**: ao aditar um contrato, o novo valor total não pode ultrapassar `125%` do valor inicial do contrato.
- **Proteção contra supressão indevida**: não é possível reduzir a quantidade contratada de um item para menos do que já foi empenhado, nem remover um produto que já possua empenho vinculado.
- **Exclusão protegida**: contratos que possuam empenhos vinculados não podem ser excluídos.
- **Cálculo de saldo canônico**: `Saldo Disponível = Valor do Contrato - Soma de Empenhos e Reforços não cancelados`. Quando um empenho é encerrado com devolução de saldo ao contrato, o valor e as quantidades voltam imediatamente a ficar disponíveis.

:::info[Relatório por período]
No filtro por período do relatório de contratos, a data final não pode ser anterior à inicial, e o relatório retorna os contratos cuja vigência esteja totalmente contida no intervalo escolhido (`data_inicio >= início` e `data_fim <= fim`).
:::
