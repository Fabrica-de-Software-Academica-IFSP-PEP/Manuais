---
title: "Introdução"
sidebar_position: 1
---

# Introdução

## Objetivo

O **Sistema Auxiliar da Coordenadoria de Apoio ao Ensino (SACAE)** foi desenvolvido para integrar a **Coordenadoria de Apoio ao Ensino (CAE)**, a **Portaria**, os **Professores** e a **Administração** do IFSP — Campus Presidente Epitácio, centralizando o controle de permanência de estudantes, entrada de visitantes, movimentação de veículos, atas de turno e reservas de ambientes.

Nesta documentação, você encontra orientações práticas sobre:

- **Controle de acesso de estudantes** com cálculo automático de atrasos e validação de saídas para menores de idade
- **Gestão acadêmica** de turmas, grades de horários, optativas, alunos (com importação via CSV), responsáveis e permissões de saída
- **Gestão de visitantes, veículos autorizados e eventos institucionais**
- **Consulta de salas disponíveis e fluxo de solicitação/aprovação/realocação de reservas**
- **Redação e publicação imutável de atas de turno** com exportação em PDF padronizado
- **Relatórios gerenciais e auditoria completa (Logs do Sistema)**

---

## Regra Central do Sistema

O núcleo do SACAE cruza automaticamente o **horário atual de passagem na portaria** com:

1. A **grade semanal de aulas da turma** do estudante;
2. As **disciplinas optativas** em que o estudante está matriculado;
3. As **permissões regulares de saída** autorizadas pelos responsáveis legais;
4. As **liberações avulsas** e **eventos institucionais** vigentes cadastrados pela CAE.

Com isso, o sistema diferencia com precisão **atrasos reais** (respeitando tolerância de 10 minutos) de entradas em horários livres ou contraturno, e impede a saída não autorizada de estudantes menores de 18 anos.

---

## Principais Módulos do Sistema

### Autenticação, Perfis e Conta Pessoal
* Login seguro com credenciais institucionais (login ou e-mail)
* Controle de acesso por perfil (**ADMIN**, **CAE**, **VIGIA**, **PROFESSOR**) e permissões granulares (subroles)
* Tela **Meu Perfil** para edição de nome, e-mail, foto e alteração segura de senha com revogação imediata de sessões antigas

### Gestão de Alunos, Responsáveis e Permissões
* Cadastro individual e importação em lote via arquivo **CSV** com revisão interativa de inconsistências
* Vinculação de responsáveis legais (criando automaticamente autorização de acesso institucional)
* Configuração de permissões de saída em grade semanal sem colisão com aulas regulares da turma

### Gestão Acadêmica e de Espaços
* Cadastro de **Turmas** e **Optativas** com grade semanal interativa e detecção automática de conflitos de horários
* Cadastro de **Salas e Laboratórios** (tipo, capacidade, tipo de lousa e observações)
* **Reservas de Salas**: solicitação pelo professor, análise (aprovar/recusar) e proposta de realocação pela CAE com notificações em tempo real e por e-mail

### Visitantes, Veículos e Eventos
* Cadastro individual e em lote (**CSV**) de visitantes com validação de CPF e telefone opcional
* Cadastro de **Veículos Autorizados** com controle de status ativo/inativo
* Cadastro de **Eventos Institucionais** (únicos ou recorrentes) vinculando alunos e visitantes

### Operação de Portaria e Atas de Turno
* Registro em tempo real de **Entrada de Alunos**, **Saída de Alunos**, **Entrada de Visitantes** e **Entrada/Saída de Veículos**
* Redação de **Ata de Turno** com ocorrências horárias, publicação imutável (manual ou automática ao fim do turno) e exportação em **PDF**

### Relatórios e Auditoria
* Relatórios filtráveis de **Atrasos**, **Entradas de Alunos**, **Saídas de Alunos**, **Entradas de Visitantes** e **Movimentação de Veículos**
* **Logs do Sistema** para rastreabilidade completa das ações administrativas

---

## Escopo e Limitações

* O SACAE não possui integração direta via banco de dados com o SUAP; a carga em massa de alunos e visitantes é realizada através de planilhas **CSV** padronizadas.
* O sistema não substitui diários de classe ou lançamento de notas, atuando especificamente no apoio operacional da CAE, portaria e reserva de espaços do campus.
