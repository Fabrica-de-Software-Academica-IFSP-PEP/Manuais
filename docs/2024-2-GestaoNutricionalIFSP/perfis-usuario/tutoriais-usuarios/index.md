---
title: "Usuários e Auditoria"
sidebar_label: "Guia Completo"
sidebar_position: 1
---

# Usuários e Auditoria

**Localização**: Menu lateral → **Administração** → **Usuários** (`/usuarios`) e **Auditoria** (`/atividades`)

## Visão Geral

O grupo **Administração** reúne o gerenciamento de contas de **nutricionistas / operadores** do SGN e o **Histórico de Atividades (Auditoria)** com o registro rastreável das principais ações realizadas no sistema.

Todos os usuários autenticados compartilham acesso completo aos módulos operacionais do SGN.

## 1. Gestão de Usuários

**Rota**: `/usuarios`

![Listagem de usuários cadastrados](../../img/telausuario/telausuarios.png)

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **NOME** | Nome completo do usuário |
| **PRONTUÁRIO** | Identificação institucional única |
| **EMAIL** | E-mail cadastrado (usado também para recuperação de senha) |
| **CPF** | CPF validado |
| **TELEFONE** | Telefone de contato |
| **AÇÕES** | Menu consolidado (`⋮`) para editar ou excluir |

### Cadastrar novo usuário

1. Acesse **Administração → Usuários**.
2. Clique no botão **Cadastrar Usuário** (`/register`).
3. Preencha todos os **campos obrigatórios**:
   - **Nome**: mínimo de 3 caracteres.
   - **Prontuário**: formato institucional de **2 letras + 1 a 11 dígitos** (único no sistema).
   - **E-mail**: e-mail válido e único no sistema.
   - **CPF**: formato `XXX.XXX.XXX-XX` com validação de dígitos verificadores.
   - **Telefone**: telefone válido com DDD.
   - **Senha** e **Confirmar senha**: mínimo de **6 caracteres** (use o ícone de olho para exibir/ocultar).

![Formulário de cadastro de usuário](../../img/telausuario/cadastrar.png)

4. Clique em **Cadastrar / Salvar** para concluir.

### Editar ou excluir um usuário

1. Localize o usuário na tabela.
2. Abra o menu **`⋮`** na coluna **Ações** e clique em **Editar** (`/usuarios/edit/:id`) ou **Excluir**.

:::warning[Regras e bloqueios]
- **Prontuário e e-mail únicos**: o sistema bloqueia cadastros duplicados.
- **Autoexclusão bloqueada**: não é possível excluir a própria conta atualmente logada.
:::

## 2. Alterar a própria senha

**Rota**: `/change-password`

1. Clique no seu nome/avatar no canto superior direito da tela.
2. Selecione **Alterar senha**.
3. Informe os campos solicitados e confirme para atualizar sua credencial.

![Tela de alteração de senha](../../img/telausuario/alterar-senha.png)

*(Caso tenha esquecido a senha antes de entrar no sistema, siga o guia [Recuperar Senha](../../login/tutorial-recuperar-senha/index.md).)*

## 3. Auditoria — Histórico de Atividades

**Rota**: `/atividades`

Em **Administração → Auditoria**, é possível consultar o histórico paginado de operações registradas pelo sistema, incluindo cancelamentos de pedidos com motivo e **estornos automáticos de saldo em pagamentos parciais**.

![Tela de histórico de atividades e auditoria](../../img/telainicio/auditoria.png)

### Colunas exibidas

| Coluna | Descrição |
| :--- | :--- |
| **TIPO** | Categoria/evento registrado |
| **DESCRIÇÃO** | Resumo detalhado da operação executada |
| **USUÁRIO** | Responsável pela ação |
| **DATA/HORA** | Momento exato do registro |
