---
title: Vigia (Portaria)
sidebar_position: 2
description: Guia operacional passo a passo da portaria para entrada/saída de alunos, controle de visitantes, veículos e ata de turno.
---

# Guia do Vigia (Portaria)

:::info Módulo Operacional da Portaria
Guia rápido e consolidado de todas as rotinas do perfil **Vigia**: controle de entrada e saída de estudantes, visitantes por CPF, veículos autorizados e ata oficial de turno. Para o detalhamento aprofundado de cada tela, consulte os módulos [Portaria](../portaria/portaria/), [Veículos](../veiculos/veiculos/) e [Atas](../atas/atas/).
:::

## 1. Painel Inicial do Vigia (`/home`)

Ao entrar no sistema com o perfil **Vigia**, a tela inicial exibe cartões de acesso rápido para as operações diárias da portaria e o resumo dos registros recentes.

![Painel inicial do Vigia](../img/fluxos/vigia-home.png)

---

## 2. Entrada de Alunos (`/vigia/entrada-aluno`)

Tela utilizada para registrar a chegada de estudantes no campus e validar automaticamente se há atraso, horário vago ou entrada regular.

### Fluxo animado (com cursor e seletor `Entrada | Saída`)

![Fluxo animado da entrada de alunos](../img/fluxos/vigia-entrada-aluno.gif)

### Passo a passo
1. Acesse **Portaria → Entrada de Alunos** (ou clique no cartão correspondente na tela inicial).
2. Clique no campo de busca de **prontuário** — o campo já inicia com a máscara fixa **`PE`**.
3. Digite os dígitos finais do prontuário (ex.: `3001234` → `PE3001234`) ou busque pelo nome e selecione o estudante na lista:

![Seleção do aluno na entrada](../img/telaportaria/entrada_aluno.png)

4. Confira os dados do aluno e o status calculado automaticamente a partir da grade semanal:
   - **Entrada regular:** dentro do horário de aula ou da tolerância de **10 minutos**;
   - **Horário vago / Contraturno:** sem aula prevista no horário da chegada;
   - **Atraso identificado:** chegada após a tolerância da aula em andamento (com cálculo automático de minutos de atraso).
5. Clique em **Liberar Entrada** para confirmar o registro.
6. Para alternar diretamente para a tela de saída sem usar o menu, utilize o seletor **`Entrada | Saída`** no canto superior direito.

:::caution Bloqueio de Movimentação Duplicada
Não é permitido registrar duas **entradas** consecutivas para o mesmo aluno sem que haja uma **saída** registrada entre elas. Se o estudante já possuir uma entrada em aberto no dia, o sistema exibirá o alerta de bloqueio na tela:
:::

![Bloqueio de entrada duplicada na portaria](../img/fluxos/vigia-entrada-duplicada.gif)

---

## 3. Saída de Alunos (`/vigia/saida-aluno`)

Tela utilizada para validar e registrar a saída de estudantes do campus.

### Passo a passo
1. Acesse **Portaria → Saída de Alunos** (ou clique em **Saída** no seletor **`Entrada | Saída`**).
2. Digite o **prontuário** (`PE...`) ou nome do estudante e selecione-o na lista.
3. Confira a validação automática exibida pelo sistema:
   - **Estudante maior de idade:** liberação validada conforme as regras do campus;
   - **Estudante menor de idade:** verifica se há **permissão ativa** vinculada ao responsável ou se o turno regular já foi encerrado (com tolerância de 10 minutos após o término da última aula).
4. Clique em **Liberar Saída** para concluir o registro (o sistema valida a margem de **±10 minutos** em relação ao relógio do servidor).

![Tela de saída de alunos](../img/telaportaria/saida_aluno.png)

:::warning Atenção para Menores de Idade
Se o estudante for menor de idade e não possuir permissão válida para o horário atual, o sistema sinalizará a restrição para que a portaria siga o procedimento institucional junto à CAE/responsável.
:::

---

## 4. Controle de Visitantes (`/vigia/visitantes`)

Tela para localizar visitantes externos pelo **CPF**, consultar permissões vigentes e registrar entradas na portaria.

### Passo a passo
1. Acesse **Portaria → Visitantes**.
2. Informe o **CPF** do visitante no campo de busca (com máscara automática).
   - Caso o visitante ainda não possua cadastro, utilize o formulário exibido para cadastrá-lo rapidamente (o campo **Telefone de Contato (opcional)** pode ficar em branco).
3. Ao selecionar o visitante, consulte as seções recolhíveis de histórico e permissões ativas.
4. Clique em **Liberar entrada** para registrar o acesso ao campus.

![Controle de visitantes na portaria](../img/telaportaria/entrada_visitante.png)

:::info Segurança na Portaria
Por regra de auditoria, o perfil **Vigia** não possui exclusão de visitantes na portaria — alterações cadastrais e remoções são exclusivas da CAE.
:::

---

## 5. Controle de Veículos (`/vigia/veiculos`)

Tela para consultar veículos autorizados e registrar entradas e saídas na guarita.

### Fluxo animado (`Registrar entrada` → `Registrar saída`)

![Fluxo animado de entrada e saída de veículos](../img/fluxos/vigia-veiculos.gif)

### Passo a passo
1. Acesse **Portaria → Veículos**.
2. Pesquise pela **placa**, cor ou tipo do veículo autorizado.
3. Na chegada do veículo, clique no botão verde **Registrar entrada**.
4. Assim que a entrada é confirmada, o status muda para **No campus** e o botão torna-se vermelho (**Registrar saída**).
5. Na saída do veículo, clique em **Registrar saída** para encerrar a movimentação e atualizar o relatório da CAE.

---

## 6. Cadastrar Ata de Turno (`/vigia/cadastrar-ata`)

Tela utilizada para registrar ocorrências e observações oficiais durante o turno da portaria.

### Passo a passo
1. Acesse **Portaria → Cadastrar Ata** (requer subrole `ESCREVER_ATA` ou perfil `VIGIA`/`ADMIN`).
2. Preencha o relato da ocorrência no editor da ata.
3. Clique em **Adicionar** para gravar o registro no rascunho da ata vigente do turno.
4. Ao final do expediente, clique em **Publicar Ata** para torná-la oficial e imutável (é obrigatório possuir ao menos uma ocorrência registrada para publicar).

![Tela de cadastro de ata de turno](../img/telaatas/cadastro_ata.png)

---

## 7. Registro e Visualização de Atas (`/vigia/atas` e `/vigia/atas/:id`)

Consulta do histórico de atas de turno e exportação do documento oficial em PDF.

### Passo a passo
1. Acesse **Portaria → Registro de Atas** para listar as atas publicadas.
2. Clique em **Ver ATA** na linha desejada para abrir o detalhamento completo:

![Lista de atas registradas na portaria](../img/telaatas/registro_atas.png)

3. Na tela de visualização (`/vigia/atas/:id`), revise os registros do turno e clique em **Baixar PDF** para gerar o documento oficial formatado via OpenPDF:

![Visualização da ata com botão Baixar PDF](../img/fluxos/vigia-visualizar-ata.png)
