---
title: "Alimentos — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Alimentos — Passo a Passo

**Localização**: Menu lateral → **Alimentação** → **Alimentos** (`/alimentos`)

## 1. Cadastrar um novo alimento

1. No menu lateral, clique em **Alimentação → Alimentos**.
2. Clique no botão **Novo Alimento** no canto superior direito.
3. Preencha os dados do formulário (`/alimentos/create`):
   - **Nome do alimento**: utilize nomes específicos (ex.: *"Arroz branco cozido"*).
   - **Categoria**: selecione o grupo alimentar correspondente.
   - **Calorias (`kcal`)** e **Umidade (`%`)**: valores referentes a **100 g** do alimento.
   - **Composição nutricional**: adicione os macronutrientes e micronutrientes disponíveis com seus respectivos valores.

![Formulário de cadastro de alimento](../../img/telaalimento/cadastro.png)

4. Clique em **Cadastrar / Salvar** para concluir.

## 2. Visualizar detalhes nutricionais

1. Localize o alimento na tabela utilizando o campo de busca.
2. Abra o menu **`⋮`** na coluna **Ações** e clique em **Visualizar**.
3. Confira a composição completa de nutrientes por 100 g.

## 3. Editar um alimento

1. Abra o menu **`⋮`** na linha do alimento e clique em **Editar** (`/alimentos/edit/:id`).
2. Atualize os dados básicos ou os valores dos nutrientes.
3. Salve as alterações.

## 4. Excluir um alimento

1. Abra o menu **`⋮`** na linha correspondente e clique em **Excluir**.
2. Confirme a remoção na janela de confirmação.

:::warning[Atenção]
O sistema impede a exclusão de alimentos vinculados a um ou mais **pratos**. Remova primeiro o ingrediente dos pratos relacionados caso precise excluí-lo.
:::
