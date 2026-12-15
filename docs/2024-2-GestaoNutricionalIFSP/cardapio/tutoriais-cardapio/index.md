---
title: "Cardápios — Passo a Passo"
sidebar_label: "Passo a Passo"
sidebar_position: 2
---

# Cardápios — Passo a Passo

**Localização**: Menu lateral → **Alimentação** → **Cardápios** (`/cardapio`)

## Pré-requisitos

Certifique-se de possuir [Alimentos](../../alimento/tutoriais-alimento/index.md) e [Pratos](../../prato/tutoriais-prato/index.md) cadastrados.

## 1. Cadastrar um novo cardápio

1. No menu lateral, clique em **Alimentação → Cardápios** *(ou **Calendário**)* e clique em **+ Novo Cardápio**.
2. Preencha os dados do cardápio (`/new-cardapio`):
   - **Nome do cardápio** e **descrição** (opcional).
   - **Data** de programação (se aplicável).
   - **Refeições e Pratos**: selecione o tipo de refeição (ex.: Café da Manhã, Almoço, Lanche) e associe os pratos correspondentes. Caso necessário, cadastre uma nova refeição ou prato pelo próprio fluxo.

![Formulário de novo cardápio](../../img/telacardapio/cadastro.png)

3. Repita a inclusão para todos os pratos desejados e remova itens incorretos pelo botão de lixeira.
4. Clique em **Salvar** para concluir.

## 2. Visualizar, editar ou excluir um cardápio

1. Na listagem **Cardápios**, localize o registro usando **Buscar cardápio pelo nome...**.
2. Clique no menu de ações (**`⋮`**) na linha desejada e selecione:
   - **Visualizar**: abre refeições, pratos e informações nutricionais (`/cardapio/:id`).
   - **Editar**: permite alterar nome, datas, refeições e pratos (`/cardapio/edit/:id`).
   - **Excluir**: remove o cardápio após confirmação.

## 3. Clonar um cardápio

1. No menu **`⋮`** do cardápio que deseja reaproveitar, clique em **Clonar**.
2. Ajuste os dados solicitados no modal (como nome/data) e confirme para gerar uma cópia independente pronta para edição.

## 4. Definir o Cardápio do Dia

1. No menu **`⋮`** do cardápio desejado, selecione **Definir como Cardápio do Dia**.
2. Confirme a ação no diálogo exibido.
3. O cardápio passará a aparecer em destaque no cartão **Cardápio do Dia** no topo da página.

## 5. Usar o Calendário de Cardápios

1. Acesse **Alimentação → Calendário** (`/cardapio/calendario`) — o menu lateral destacará apenas o item **Calendário**.
2. Use as setas **`<`** e **`>`** para navegar entre os meses.
3. Clique em um dia ou no botão **+ Novo Cardápio** para visualizar, cadastrar ou editar a programação daquela data.

![Calendário mensal de cardápios](../../img/telacardapio/calendario.png)

## 6. Consultar e divulgar o Cardápio Semanal (alunos)

- Para visualizar dentro do sistema, clique em **Cardápios da Semana** no topo da página de cardápios.
- Para divulgação aos alunos, compartilhe diretamente o endereço **`<URL-do-SGN>/cardapio-semanal`**. Essa página funciona **sem login** e exibe as refeições programadas da semana.

![Página pública do cardápio semanal](../../img/telacardapio/semanal-publico.png)

:::info[Relatórios de cardápios]
O sistema também oferece rotas de relatórios para consulta e impressão de cardápios por período (versão simples e detalhada), respeitando o intervalo de datas selecionado.
:::
