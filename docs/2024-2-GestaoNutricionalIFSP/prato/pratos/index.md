---
title: "Pratos — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Pratos

**Localização**: Menu lateral → **Alimentação** → **Pratos** (`/listarPratos`)

## Visão Geral

O módulo de **Pratos** permite criar receitas e preparações combinando ingredientes da base de [Alimentos](../../alimento/alimentos/index.md). Os valores nutricionais do prato são calculados automaticamente de forma proporcional à quantidade (em gramas) de cada ingrediente e são utilizados na montagem dos [Cardápios](../../cardapio/cardapios/index.md).

![Listagem de pratos cadastrados](../../img/telaprato/telapratos.png)

## Estrutura da Tela

### Ações principais

- **Novo Prato**: abre a tela de criação de receita com seleção de ingredientes (`/cadastrarPrato`).
- **Campo de pesquisa**: filtra os pratos cadastrados em tempo real.

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **NOME** | Nome da preparação culinária |
| **DESCRIÇÃO** | Resumo da receita ou observações de preparo |
| **CALORIAS** | Total energético (`kcal`) calculado a partir dos ingredientes |
| **AÇÕES** | Menu consolidado (`⋮`) para visualizar, editar ou excluir |

## Cálculo Nutricional Automático

Para cada ingrediente adicionado ao prato, o sistema calcula proporcionalmente com base nos valores por `100 g` do alimento:

```text
Valor no prato = (Valor por 100 g × Quantidade do ingrediente em gramas) ÷ 100
```

O resumo consolida **Energia (`kcal`)**, **Carboidratos (`g`)**, **Proteínas (`g`)**, **Lipídeos (`g`)**, **Ferro (`mg`)** e **Sódio (`mg`)**, com possibilidade de gerar relatório em **PDF** na tela de visualização.

## Regras e Validações

- **Quantidades válidas**: não aceita valores negativos para os ingredientes (`min = 0`).
- **Exclusão protegida**: não é possível excluir um prato que esteja vinculado a um **cardápio**.

:::tip[Guia prático]
Consulte o [Passo a Passo de Pratos](../tutoriais-prato/index.md) para criar, editar, visualizar e exportar receitas em PDF.
:::
