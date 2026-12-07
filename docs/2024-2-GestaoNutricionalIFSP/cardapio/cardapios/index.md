---
title: "Cardápios — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Cardápios

**Localização**: Menu lateral → **Alimentação** → **Cardápios** (`/cardapio`) e **Calendário** (`/cardapio/calendario`)

## Visão Geral

O módulo de **Cardápios** organiza os [Pratos](../../prato/pratos/index.md) em refeições diárias (como café da manhã, almoço e lanche), oferece uma visualização em **calendário mensal**, permite **clonar cardápios**, destacar o **Cardápio do Dia** e disponibiliza a **página pública semanal para alunos** sem necessidade de login.

![Tela principal de cardápios](../../img/telacardapio/telacardapios.png)

## Estrutura da Tela

### Ações no cabeçalho

- **Calendário**: abre a grade mensal de cardápios programados (`/cardapio/calendario`).
- **Cardápios da Semana**: abre a visualização semanal (`/cardapio-semanal`).
- **+ Novo Cardápio**: abre o formulário de criação de um novo cardápio diário (`/new-cardapio`).

### Destaque do Cardápio do Dia

Logo abaixo do cabeçalho, o cartão **Cardápio do Dia** (com ícone de estrela) mostra o cardápio definido para a data atual. Caso nenhum tenha sido escolhido, basta selecionar a opção correspondente no menu de ações (`⋮`) de qualquer cardápio da listagem.

### Ações por cardápio (`⋮`)

Todas as ações de cada item ficam consolidadas no menu de **três pontos (`⋮`)**: visualizar, editar, clonar, definir como cardápio do dia e excluir.

:::info[Remoção do botão "Compartilhar"]
O antigo botão **Compartilhar** foi removido da tela de cardápios. Para divulgação aos alunos, basta disponibilizar diretamente o endereço público **`/cardapio-semanal`**.
:::

## Calendário de Cardápios

Em **Alimentação → Calendário** (`/cardapio/calendario`), é possível navegar entre meses (`<` e `>`), visualizar os cardápios agendados por dia e cadastrar ou editar programações diretamente pela data.

![Calendário mensal de cardápios](../../img/telacardapio/calendario.png)

## Consulta Pública para Alunos

**Rota**: `/cardapio-semanal`

A rota **`/cardapio-semanal`** é **pública (não exige login)** e consome um endpoint somente leitura (`GET /cardapio-semanal-publico`), permitindo que estudantes e servidores consultem as refeições planejadas da semana sem redirecionamento para a tela de login.

- Por segurança e desempenho, a consulta pública limita o intervalo a no máximo **14 dias** por requisição.

![Visão pública do cardápio semanal para alunos](../../img/telacardapio/semanal-publico.png)

## Regras e Validações

- **Datas livres**: as telas ativas de criação e calendário permitem agendar ou consultar datas passadas, atuais e futuras.
- **Cálculo nutricional**: os totais energéticos e nutricionais refletem os pratos vinculados às refeições do cardápio.
- **Identidade visual**: todas as ações seguem a paleta verde padrão do SGN, sem duplicação de botões na tabela.

:::tip[Guia prático]
Veja todas as operações detalhadas em [Cardápios — Passo a Passo](../tutoriais-cardapio/index.md).
:::
