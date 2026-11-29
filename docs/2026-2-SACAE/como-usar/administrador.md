---
title: Administrador
sidebar_position: 5
description: Gestão de usuários, roles, subroles, turnos de vigias e logs de auditoria do SACAE.
---

# Guia do Administrador

:::info Módulo de Governança e Auditoria do Sistema
Guia completo para administração de contas por perfil, atribuição granular de permissões (subroles), definição de turnos de vigias e consulta aos logs de auditoria. Para o detalhamento aprofundado, consulte [Perfis e Usuários](../perfis-usuario/perfis/) e [Auditoria e Logs](../auditoria/logs/).
:::

## 1. Gestão de Usuários (`/admin/usuarios`)

Tela organizada em abas por tipo de conta (**Funcionários CAE**, **Vigias** e **Professores**), permitindo pesquisar, criar, editar e remover contas de acesso.

![Gestão de Usuários com abas por perfil e botão de novo usuário](../img/telausuarios/telausuarios.png)

### Fluxo animado: Cadastrar conta, turno e permissões (subroles)

![Fluxo animado de cadastro de usuário e configuração de subroles](../img/fluxos/admin-usuarios.gif)

### Passo a passo para cadastrar um usuário
1. Acesse **Administração → Gestão de Usuários** e selecione a aba desejada (`Funcionários CAE`, `Vigias` ou `Professores`).
2. Clique no botão de criação (**`+ Novo funcionário CAE`**, **`+ Novo vigia`** ou **`+ Novo professor`**).
3. Preencha **Nome completo** (mínimo 3 caracteres), **Login** (mínimo 3 caracteres), **E-mail institucional** válido e **Senha inicial**.
4. Ao cadastrar na aba **Vigias**, você pode informar **Início do turno** e **Fim do turno** (quando preenchidos, ambos devem ser informados e não podem ser iguais).
5. Caso queira conceder acessos extras além do perfil padrão, marque as **Subroles** desejadas:

| Grupo | Subroles Disponíveis |
| :--- | :--- |
| **Portaria (Vigia)** | `ESCREVER_ATA`, `ACESSO_ATA`, `CONTROLE_ENTRADA_ALUNO`, `CONTROLE_SAIDA_ALUNO`, `CONTROLE_VISITANTES`, `CONSULTA_VEICULOS` |
| **Gestão CAE** | `GERIR_TURMAS`, `GERIR_SALAS`, `GERIR_ALUNOS`, `GERIR_OPTATIVAS`, `GERIR_VISITANTES`, `GERIR_EVENTOS`, `GERIR_VEICULOS`, `GERIR_PERMISSOES`, `GERIR_RESERVAS`, `ACESSO_RELATORIOS` |
| **Professor** | `SOLICITAR_RESERVAS` |
| **Administração Delegada** | `GERIR_VIGIAS` *(permitida apenas para contas não-`VIGIA`)* |

6. Clique em **Salvar usuário**.

:::info Administração Delegada (`GERIR_VIGIAS`)
Usuários da CAE ou Professores com a subrole `GERIR_VIGIAS` podem acessar `/admin/usuarios` exclusivamente para manter contas da aba **Vigias**, sem acesso aos demais perfis administrativos. Por segurança, contas com perfil `VIGIA` não podem receber a subrole `GERIR_VIGIAS`.
:::

---

## 2. Logs de Auditoria (`/admin/logs`)

Tela destinada ao rastreamento das ações críticas executadas no sistema (criação/edição/exclusão de cadastros, vínculos de responsáveis, aprovações de reserva, publicação de atas e movimentações de portaria).

### Passo a passo
1. Acesse **Administração → Logs de Auditoria**.
2. Utilize os filtros superiores (período, usuário, ação ou busca livre) e clique em **Filtrar**.
3. Analise na tabela a data/hora, o usuário responsável e a descrição detalhada de cada operação registrada.

![Tela de Logs de Auditoria do Sistema com filtros e listagem de registros](../img/telalogs/logs_sistema.png)

---

## 3. Acesso Transversal

O perfil **Administrador** possui acesso completo a todos os módulos de **Portaria (Vigia)**, **CAE** e **Professor**, além de atalhos diretos no painel inicial (`/home`) para criação rápida de contas e auditoria.
