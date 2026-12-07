---
title: "Tutoriais: Gestão de Visitantes"
sidebar_position: 2
---

# Tutoriais: Gestão de Visitantes

**Localização**: Menu principal → Visitantes → Gerenciar Visitantes

---

## Como Cadastrar um Novo Visitante

1. Acesse **Visitantes → Gerenciar Visitantes**.
2. Clique em **Novo visitante**.

![Formulário de Cadastro de Visitante](../../img/telavisitantes/formulario_visitante.png)

3. Preencha os campos:
   * **Nome completo** *(obrigatório, entre 3 e 50 caracteres, apenas letras)*
   * **CPF** *(obrigatório, único e válido)*
   * **Telefone de Contato** *(opcional — quando informado, informe DDD + número válido)*
4. Clique em **Salvar Visitante**.

---

## Como Importar Visitantes em Lote via CSV

1. Na tela **Gestão de Visitantes**, clique em **Importar CSV**.

![Importação em Lote de Visitantes](../../img/telavisitantes/lote_visitantes.png)

2. Clique em **Baixar modelo CSV** caso queira um arquivo-base já formatado (`nome,cpf,telefone`).
3. Carregue o arquivo `.csv`. O sistema valida automaticamente todas as linhas:
   * Linhas **sem telefone** são aceitas normalmente (campo opcional).
   * Linhas com **CPF inválido**, **telefone malformado** ou **duplicado** são destacadas para correção manual ou exclusão do lote.
4. Clique em **Efetuar Cadastro em Lote** para concluir.
