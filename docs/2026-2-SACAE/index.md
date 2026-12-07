---
title: "Manual do Sistema SACAE - IFSP PEP"
sidebar_position: 1
description: Manual oficial do Sistema Auxiliar da Coordenadoria de Apoio ao Ensino (SACAE) — IFSP Campus Presidente Epitácio.
---

# Manual do Sistema SACAE — IFSP PEP

Bem-vindo ao **Manual Oficial do Sistema Auxiliar da Coordenadoria de Apoio ao Ensino (SACAE)** do **IFSP — Campus Presidente Epitácio**.

Desenvolvido pela Fábrica de Software Acadêmica, o SACAE integra em tempo real a **Portaria**, a **Coordenadoria de Apoio ao Ensino (CAE)**, os **Professores** e a **Administração**, substituindo controles manuais em papel por registros rastreáveis, validações automáticas de horários e relatórios vetoriais em PDF.

| Informação | Detalhe |
| :--- | :--- |
| **Instituição** | IFSP — Campus Presidente Epitácio |
| **Sigla** | SACAE (Sistema Auxiliar da Coordenadoria de Apoio ao Ensino) |
| **Versão** | 2026.2 |
| **Perfis de Acesso** | Administrador · CAE · Vigia (Portaria) · Professor |
| **Identidade Visual** | Verde Institucional (`#2A850E` / `#005C00`) · Suporte a Modo Claro e Modo Escuro |

![Tela Inicial do SACAE](img/telahome/telahome.png)

---

## O que o sistema resolve

A regra central do SACAE é o cruzamento automático entre o **horário de passagem na portaria** e a **grade semanal e disciplinas de cada estudante**, diferenciando com precisão:

- **Horários vagos (janelas)** ou atividades em **contraturno**;
- **Atrasos reais**, considerando a tolerância de **10 minutos** sobre o início da aula;
- **Saídas antecipadas**, validando automaticamente maioridade ou permissões vinculadas aos responsáveis legais (com margem operacional de **±10 minutos** no registro);
- **Movimentação de visitantes e veículos autorizados**, além do **agendamento e realocação de salas e laboratórios**.

---

## Perfis de Acesso (RBAC) e Guias Rápidos

Escolha abaixo o guia rápido correspondente ao seu perfil ou navegue diretamente pelos **17 módulos detalhados** no menu lateral:

| Perfil | Responsabilidade Principal | Guia Rápido |
| :--- | :--- | :--- |
| **Todos os Usuários** | Login, navegação, atalhos (`Ctrl+K`), notificações, tema claro/escuro e Meu Perfil | [Primeiros Passos](como-usar/primeiros-passos.md) |
| **Vigia (Portaria)** | Entrada/saída de alunos, controle de visitantes por CPF, controle de veículos e ata de turno | [Guia do Vigia](como-usar/vigia.md) |
| **CAE** | Turmas, alunos (CSV), optativas, responsáveis, permissões, visitantes, veículos, eventos, salas/reservas e relatórios PDF | [Guia da CAE](como-usar/cae.md) |
| **Professor** | Consulta de disponibilidade, solicitação de salas/laboratórios e resposta a propostas de realocação | [Guia do Professor](como-usar/professor.md) |
| **Administrador** | Gestão de usuários, atribuição de roles/subroles, turnos de vigias e logs de auditoria | [Guia do Administrador](como-usar/administrador.md) |

---

## Fluxo Integrado do Sistema

| Etapa | Responsável | Ação no SACAE |
| :---: | :--- | :--- |
| **1** | **Administrador** | Cadastra usuários, define perfis (`ADMIN`, `CAE`, `VIGIA`, `PROFESSOR`), turnos e permissões granulares (subroles) |
| **2** | **CAE** | Cadastra salas e turmas, importa alunos/visitantes (manualmente ou via CSV), configura optativas, responsáveis e permissões de saída |
| **3** | **Professor** | Consulta ambientes livres e envia solicitações de reserva para análise da CAE |
| **4** | **Vigia** | Registra entradas/saídas de alunos, visitantes e veículos em tempo real e redige/publica a ata oficial do turno |
| **5** | **CAE** | Aprova/realoca reservas, gerencia eventos institucionais, acompanha atrasos e exporta relatórios vetoriais em PDF |

:::info Integração com o SUAP e Escopo
- O SACAE **não** possui integração direta via banco de dados com o SUAP; a importação em lote de alunos e visitantes é feita por **arquivos CSV padronizados** com assistente de correção interativa.
- O sistema **não** substitui diários de classe ou notas pedagógicas, concentrando-se no controle de acesso, permanência no campus, atas da portaria e reservas de ambientes.
:::

---

## Recursos Transversais (Atalhos, Notificações e Modo Escuro)

- **Navegação Rápida (`Ctrl + K`):** Em qualquer tela autenticada, pressione **`Ctrl + K`** (ou acesse **Atalhos** no menu do usuário) para saltar instantaneamente para qualquer módulo liberado ao seu perfil.
- **Central de Notificações:** O ícone de sino na barra superior exibe avisos em tempo real sobre solicitações, aprovações, recusas e propostas de realocação de salas.
- **Tema Claro / Escuro:** Alterne entre o modo claro e o modo escuro pelo menu do usuário (ideal para guaritas no período noturno).

![Janela de atalhos rápidos aberta pelo comando Ctrl+K](img/fluxos/primeiros-passos-atalhos.png)

---

## Como Navegar neste Manual

Utilize o **menu lateral à esquerda** para alternar entre as seções e o **índice à direita** para saltar entre os tópicos de cada página:

- **Introdução e Guias por Perfil (`Guias por Perfil`):** Visão consolidada por papel de usuário com **GIFs animados** dos principais fluxos.
- **Módulos Detalhados (17 módulos):** Cada módulo possui **Visão Geral** (elementos da tela e regras de negócio) e **Tutoriais** (passo a passo completo com capturas, validações e exemplos práticos).

---

## Tecnologias do Sistema

| Camada | Tecnologias Utilizadas |
| :--- | :--- |
| **Front-end** | Angular, TypeScript, PrimeNG, Tailwind CSS e SCSS com Modo Claro e Modo Escuro |
| **Back-end** | Java 21 (LTS), Spring Boot, Spring Security (JWT + Refresh Token + RBAC), Spring Data JPA / Hibernate, OpenPDF e Spring Mail |
| **Banco de Dados** | PostgreSQL |
| **Exportação de Documentos** | jsPDF (PDF vetorial nos relatórios da CAE) e OpenPDF (atas oficiais da portaria) |
