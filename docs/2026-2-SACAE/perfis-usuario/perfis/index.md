---
title: "Perfis de Usuário e Permissões"
sidebar_position: 1
---

# Perfis de Usuário e Permissões

**Localização**: Menu principal → Administração → Usuários (ou Menu do Usuário → Meu Perfil)

---

## Visão Geral

O **SACAE** utiliza um modelo de controle de acesso baseado em **Perfis (Roles)** combinados com **Permissões específicas (Subroles)**. Isso garante que cada servidor visualize e opere apenas as telas compatíveis com suas atribuições no campus.

![Gestão de Usuários do SACAE](../../img/telausuarios/telausuarios.png)

## Perfis Disponíveis no Sistema

### Administrador (`ADMIN`)
* Acesso completo a todos os módulos do sistema.
* Cadastro, edição e exclusão de usuários de **CAE**, **Vigias** e **Professores**.
* Configuração individual de permissões (subroles) e consulta aos **Logs do Sistema**.

### CAE (`CAE`)
* Gestão acadêmica e de controle de acesso: **Alunos**, **Responsáveis**, **Permissões de Saída**, **Turmas**, **Optativas**, **Salas**, **Visitantes**, **Veículos Autorizados** e **Eventos**.
* Análise (aprovação, recusa e proposta de realocação) de **Reservas de Salas** solicitadas por professores.
* Consulta a todos os **Relatórios** e **Atas** (conforme subroles habilitadas).
* Pode gerir contas de vigias quando possuir a permissão `GERIR_VIGIAS`.

### Vigia (`VIGIA`)
* Operação em tempo real na portaria: **Entrada de Alunos**, **Saída de Alunos**, **Entrada de Visitantes** e **Consulta/Movimentação de Veículos Autorizados**.
* Redação e fechamento da **Ata de Turno** (com horário de início e fim de turno configurados para fechamento automático caso permaneça aberta).

### Professor (`PROFESSOR`)
* Consulta de salas e laboratórios disponíveis por data, faixa de horário, tipo de sala, tipo de lousa e capacidade.
* Solicitação de reserva de salas e acompanhamento em tempo real do status (**Pendente**, **Aprovada**, **Recusada**, **Aguardando Confirmação de Realocação** ou **Cancelada**).

---

## Tela Meu Perfil

Qualquer usuário autenticado pode acessar **Meu Perfil** pelo botão do usuário no canto superior direito para atualizar nome de exibição, e-mail institucional, foto (upload do computador ou URL válida) e senha.

As permissões detalhadas da conta ficam recolhidas por padrão no cartão lateral, sendo exibidas apenas quando o usuário clica em **Ver permissões**.

![Tela Meu Perfil](../../img/telaperfil/telaperfil.png)
