---
title: "Fornecedores — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Fornecedores

**Localização**: Menu lateral → **Fornecimento** → **Fornecedores** (`/fornecedores`)

## Visão Geral

O módulo de **Fornecedores** gerencia as empresas que fornecem produtos à instituição. O cadastro de fornecedores é pré-requisito para a criação de [Contratos](../../contrato/contratos/index.md), emissão de [Empenhos](../../empenho/empenhos/index.md) e realização de [Pedidos](../../pedido/pedidos/index.md).

![Listagem de fornecedores cadastrados](../../img/telafornecedor/telafornecedores.png)

## Estrutura da Tela

### Barra de ações e busca

- **Cadastrar Fornecedor**: botão principal no canto superior direito para incluir uma nova empresa.
- **Campo de pesquisa**: filtra a tabela em tempo real conforme a digitação (CNPJ, nome fantasia ou razão social).

### Colunas da tabela

| Coluna | Descrição |
| :--- | :--- |
| **CNPJ** | Número do Cadastro Nacional de Pessoa Jurídica formatado |
| **NOME FANTASIA** | Nome comercial da empresa |
| **RAZÃO SOCIAL** | Nome empresarial oficial |
| **TELEFONE** | Telefone de contato cadastrado |
| **AÇÕES** | Menu consolidado (`⋮`) com opções para visualizar, editar e excluir |

## Dados Armazenados

Cada fornecedor reúne:

- **Dados empresariais**: CNPJ, Razão Social e Nome Fantasia.
- **Contatos**: telefone celular, telefone fixo, nome do responsável e telefone do responsável.
- **Endereço**: CEP, estado, cidade, rua, número e bairro.

## Regras e Validações

- **Validação de CNPJ**: aplica máscara `XX.XXX.XXX/XXXX-XX`, verifica dígitos verificadores e impede duplicidade.
- **Integridade referencial**: não é possível excluir um fornecedor que possua **contratos** vinculados.

:::tip[Guia prático]
Consulte o [Passo a Passo de Fornecedores](../tutoriais-fornecedor/index.md) para cadastrar, visualizar, editar ou excluir registros.
:::
