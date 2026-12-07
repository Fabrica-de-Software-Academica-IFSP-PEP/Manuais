---
title: "Gestão de Alunos"
sidebar_position: 1
---

# Gestão de Alunos

**Localização**: Menu principal → Alunos → Gerenciar Alunos

---

## Visão Geral

O módulo de **Gestão de Alunos** centraliza o cadastro de todos os estudantes do campus. Os dados cadastrados aqui alimentam diretamente a [Portaria](../../portaria/portaria/), as [Permissões de Saída](../../permissoes/permissoes/), a [Vinculação de Responsáveis](../../responsaveis/responsaveis/), as [Optativas](../../optativas/optativas/), os [Eventos](../../eventos/eventos/) e todos os [Relatórios](../../relatorios/relatorios/).

![Listagem de Alunos no SACAE](../../img/telaalunos/telaalunos.png)

## Características da Interface

### Ações Principais
* **Novo aluno**: abre o formulário para cadastro individual.
* **Importar CSV (Lote)**: permite importar dezenas ou centenas de estudantes de uma só vez a partir de uma planilha CSV.
* **Filtros e Busca**: pesquisa rápida por nome, prontuário, turma e status (**Ativo / Inativo**).

### Informações Exibidas
* **Foto / Avatar**, **Nome completo** e **Prontuário** (formato padrão IFSP: `PE999999X`)
* **Turma vinculada** e **Idade / Data de Nascimento** (usada automaticamente para identificar estudantes menores de 18 anos)
* **Status** (**Ativo** ou **Inativo**)
* **Ações**: visualizar detalhes completos (incluindo responsáveis, permissões e liberações), editar dados ou inativar/excluir o registro.

## Validações Automáticas do Sistema
* **Prontuário** obrigatório, único e no padrão institucional `PE` + 6 dígitos + dígito verificador (`0–9` ou `X`).
* **Nome** obrigatório, apenas letras (até 50 caracteres).
* **Data de nascimento** obrigatória, não futura, com idade entre **14 e 120 anos**.
* **Turma** obrigatória (selecionada dentre as turmas cadastradas).
* **Foto** opcional (upload de imagem ou link `http(s)://` válido).
