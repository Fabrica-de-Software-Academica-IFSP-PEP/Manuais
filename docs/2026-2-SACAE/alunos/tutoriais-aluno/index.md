---
title: "Tutoriais: Gestão de Alunos"
sidebar_position: 2
---

# Tutoriais: Gestão de Alunos

**Localização**: Menu principal → Alunos → Gerenciar Alunos

---

## Como Cadastrar um Aluno Individualmente

1. Acesse **Alunos → Gerenciar Alunos**.
2. Clique no botão **Novo aluno**.

![Formulário de Cadastro de Aluno](../../img/telaalunos/formulario_aluno.png)

3. Preencha os campos solicitados:
   * **Prontuário** *(obrigatório, ex.: `PE301451X`)*
   * **Nome completo** *(obrigatório, apenas letras, até 50 caracteres)*
   * **Data de nascimento** *(obrigatória; idade mínima de 14 anos)*
   * **Turma** *(obrigatória — selecione a turma do estudante)*
   * **Foto** *(opcional — envio de arquivo de imagem ou link `http(s)://`)*
   * **Status Ativo** *(marcado por padrão)*
4. Clique em **Salvar**.

---

## Como Importar Alunos em Lote via CSV

A importação em lote agiliza a carga semestral de turmas inteiras a partir de planilhas exportadas.

1. Na tela **Gestão de Alunos**, clique em **Importar CSV**.

![Tela de Importação em Lote de Alunos](../../img/telaalunos/lote_alunos.png)

2. Caso precise de referência, clique em **Baixar modelo CSV** para obter um arquivo pronto com o cabeçalho padrão.
3. Selecione a **Turma de destino** à qual os alunos importados serão vinculados.
4. Envie ou arraste o arquivo `.csv`.
5. O sistema analisa automaticamente cada linha, separando:
   * **Válidos**: prontos para cadastro imediato.
   * **Já cadastrados**: prontuários já existentes no sistema (ignorados automaticamente sem duplicar).
   * **Com inconsistências**: destacados com o motivo exato (ex.: prontuário fora do padrão, idade inválida ou nome incorreto), permitindo **corrigir manualmente** linha a linha ou **pular** antes de efetuar o lote.
6. Clique em **Efetuar Cadastro em Lote** e acompanhe o resumo final da importação.

---

## Como Editar, Inativar ou Visualizar Detalhes de um Aluno

1. Localize o estudante na listagem utilizando a busca por nome ou prontuário.
2. Clique em **Visualizar** para consultar o perfil completo do aluno (turma, optativas, responsáveis vinculados e permissão de saída).
3. Clique em **Editar** para alterar dados cadastrais, trocar de turma *(conflitos de permissão com a nova grade são ajustados automaticamente)* ou alterar o status para **Inativo** *(inativar um aluno desativa automaticamente sua permissão de saída vigente)*.
