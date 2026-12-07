---
title: "Introdução e Navegação"
sidebar_label: "Visão Geral e Interface"
sidebar_position: 1
---

# Introdução e Navegação

## Objetivo

O **Sistema de Gestão Nutricional (SGN)** foi desenvolvido pela Fábrica de Software Acadêmica do IFSP — Campus Presidente Epitácio para modernizar o controle da alimentação escolar, integrando o planejamento nutricional à execução de contratos, empenhos, pedidos, entregas, pagamentos e estoque.

## Tela Inicial (Dashboard)

Após realizar login, o usuário acessa a tela **Início** (`/home`), que reúne:

- **Visão geral**: cartões com indicadores rápidos de **Produtos em estoque**, **Pedidos pendentes**, **Fornecedores ativos** e **Pratos disponíveis**, cada um com link direto para a listagem correspondente.
- **Ações rápidas**: atalhos diretos para **Novo cardápio**, **Novo fornecedor**, **Novo prato** e **Novo empenho**.

![Dashboard principal do SGN](../../img/telainicio/dashboard.png)

## Estrutura da Interface

### Menu lateral (Sidebar)

A navegação principal fica em uma **barra lateral persistente e responsiva**, organizada em cinco grupos:

| Grupo | Itens disponíveis |
| :--- | :--- |
| **Início** | Dashboard principal (`/home`) |
| **Fornecimento** | Contratos, Empenhos, Fornecedores, Produtos em Estoque |
| **Financeiro** | Pedidos Realizados, Pagamento de Pedidos, Realizar Pedido |
| **Alimentação** | Cardápios, Calendário, Pratos, Alimentos |
| **Administração** | Usuários, Auditoria |

No rodapé da barra lateral está o atalho **Manual do Usuário**.

### Recolher e expandir o menu lateral

Clique na seta `<` ao lado do logotipo **SGN** para recolher a barra lateral e ganhar mais espaço horizontal para tabelas. No modo recolhido, os ícones exibem rótulos ao passar o mouse e abrem menus flutuantes com os subitens de cada grupo. Em telas menores (celulares/tablets), o menu abre como gaveta lateral.

![Menu lateral recolhido](../../img/telainicio/sidebar-recolhida.png)

### Cabeçalho superior e Busca Rápida (`Ctrl + K`)

No topo da tela, o cabeçalho exibe:

- **Busca rápida** (`Buscar no sistema...` ou atalho `Ctrl + K`): abre um modal para localizar e navegar rapidamente para qualquer módulo ou rotina do sistema.
- **Ícone do Manual**: acesso rápido a esta documentação.
- **Menu do usuário**: mostra nome e prontuário logado, com opções para **Alterar senha** e **Sair**.

![Modal de busca rápida Ctrl+K](../../img/telainicio/busca-rapida.png)

### Menu de ações nas tabelas (`⋮`)

Nas listagens do sistema, as ações por linha (como *Visualizar*, *Editar*, *Clonar*, *Registrar saída*, *Encerrar* ou *Excluir*) ficam consolidadas no botão de **três pontos (`⋮`)** na coluna **Ações**, mantendo a tabela limpa e padronizada.

## Fluxos Principais do Sistema

### Fluxo de Compras e Estoque

`Fornecedor → Produto → Contrato → Empenho (e Reforços) → Pedido → Entrega (entrada no estoque) → Pagamento → Utilização (saída do estoque)`

### Fluxo Nutricional

`Alimentos (composição nutricional) → Pratos (cálculo automático) → Cardápios e Calendário → Cardápio Semanal Público (alunos)`

### Acesso público para alunos

Os alunos podem consultar a programação semanal de refeições diretamente pela rota **`/cardapio-semanal`**, **sem necessidade de login**. Consulte o módulo de [Cardápios](../../cardapio/cardapios/index.md) para mais detalhes.
