---
title: "Pratos — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Pratos — Passo a Passo

**Localização**: Menu lateral → **Alimentação** → **Pratos** (`/listarPratos`)

## Pré-requisito

Antes de montar um prato, os ingredientes utilizados precisam existir no módulo de [Alimentos](../../alimento/tutoriais-alimento/index.md).

## 1. Cadastrar um novo prato

1. No menu lateral, acesse **Alimentação → Pratos**.
2. Clique em **Novo Prato** (`/cadastrarPrato`).
3. Preencha o **Nome** e a **Descrição** do prato.
4. Na seção de ingredientes:
   - Pesquise e selecione os **alimentos** desejados.
   - Informe a **quantidade** (em gramas) de cada ingrediente.
   - Acompanhe os **totais nutricionais** recalculados automaticamente em tempo real.
   - Para remover um ingrediente incluído por engano, clique no botão de remoção da linha.

![Tela de cadastro de prato](../../img/telaprato/cadastro.png)

5. Clique em **Salvar Prato** para concluir.

## 2. Visualizar detalhes e gerar PDF

1. Na listagem de pratos, abra o menu **`⋮`** e clique em **Visualizar** (`/vizualizarPrato/:id`).
2. A página apresenta os dados básicos, o **resumo nutricional consolidado** e a **tabela detalhada por ingrediente**.
3. Clique em **Gerar PDF** para baixar ou imprimir a ficha nutricional completa do prato.

![Visualização detalhada do prato com resumo nutricional](../../img/telaprato/visualizar.png)

## 3. Editar um prato

1. Abra o menu **`⋮`** na linha desejada e clique em **Editar** (`/editarPratos/:id`).
2. Altere nome, descrição, adicione/remova ingredientes ou ajuste quantidades (os valores nutricionais são recalculados automaticamente).
3. Salve as alterações.

## 4. Excluir um prato

1. Abra o menu **`⋮`** na linha desejada e clique em **Excluir**.
2. Confirme a exclusão no diálogo.

:::warning[Atenção]
Pratos vinculados a algum **cardápio** não podem ser excluídos até que sejam desvinculados.
:::

**Próximo passo**: monte refeições completas em [Cardápios — Passo a Passo](../../cardapio/tutoriais-cardapio/index.md).
