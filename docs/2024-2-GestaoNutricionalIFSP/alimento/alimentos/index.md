---
title: "Alimentos — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Alimentos

**Localização**: Menu lateral → **Alimentação** → **Alimentos** (`/alimentos`)

## Visão Geral

O módulo de **Alimentos** mantém a base de dados nutricional usada como matéria-prima para montar os [Pratos](../../prato/pratos/index.md) e calcular automaticamente os nutrientes dos [Cardápios](../../cardapio/cardapios/index.md). Os valores nutricionais são referenciados por **100 g** do alimento.

![Listagem de alimentos cadastrados](../../img/telaalimento/telaalimentos.png)

## Estrutura da Tela

### Ações principais

- **Novo Alimento**: abre o formulário de cadastro com informações básicas e composição nutricional (`/alimentos/create`).
- **Campo de pesquisa**: filtra alimentos em tempo real pelo nome.
- **Paginação**: navegação entre páginas da base nutricional (**Anterior** / **Próxima**).

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **NOME** | Nome completo e descritivo do alimento |
| **CATEGORIA** | Grupo alimentar vinculado (ex.: Cereais, Leguminosas, Carnes, Vegetais) |
| **CALORIAS** | Valor energético em `kcal` (por 100 g) |
| **UMIDADE** | Percentual de umidade do alimento (`%`) |
| **AÇÕES** | Menu consolidado (`⋮`) para visualizar composição, editar ou excluir |

## Regras e Validações

- **Categoria válida**: cada alimento é associado a uma categoria alimentar cadastrada (nomes de categoria são únicos no sistema).
- **Nutrientes vinculados**: macro e micronutrientes informados são associados à tabela de composição do alimento para cálculo nos pratos.
- **Exclusão protegida**: não é possível excluir um alimento que esteja sendo usado como ingrediente em algum **prato**.

:::tip[Guia prático]
Veja como cadastrar, editar, visualizar e excluir alimentos em [Alimentos — Passo a Passo](../tutoriais-alimento/index.md).
:::
