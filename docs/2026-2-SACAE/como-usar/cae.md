---
title: CAE (Coordenadoria de Apoio ao Ensino)
sidebar_position: 3
description: Gestão de turmas, alunos (CSV), optativas, responsáveis, permissões, visitantes, veículos, eventos, salas/reservas e relatórios PDF.
---

# Guia da CAE (Coordenadoria de Apoio ao Ensino)

:::info Módulo de Gestão Acadêmica, Permissões e Relatórios
Guia consolidado da Coordenadoria de Apoio ao Ensino (CAE): cadastros acadêmicos, regras de saída de estudantes, visitantes (com CSV e telefone opcional), aprovação/realocação de reservas, eventos institucionais e relatórios vetoriais em PDF.
:::

## 1. Painel Inicial da CAE (`/home`)

Ao entrar com o perfil **CAE**, o painel inicial exibe cartões de acesso rápido para as tarefas mais frequentes do setor (**Permissões de Saída**, **Reservas**, **Alunos**, **Relatórios** e **Eventos**).

![Painel inicial da CAE com ações rápidas](../img/fluxos/cae-home.png)

---

## 2. Gestão Acadêmica (Turmas, Alunos e Optativas)

### Turmas e Grades Horárias (`/cae/turmas`)
1. Acesse **Acadêmico → Turmas** (detalhes em [Turmas](../turmas/turmas/)).
2. Clique em **`+ Nova turma`** para cadastrar sigla, curso, ano letivo (a partir de 2006), semestre (`1` ou `2`) e os horários semanais de aula.
3. Essa grade semanal é usada automaticamente pela portaria para identificar atrasos reais, janelas e contraturno.

![Gestão de Turmas na CAE](../img/telaturmas/telaturmas.png)

### Alunos e Importação CSV (`/cae/alunos`)
1. Acesse **Alunos → Gestão de Alunos** (detalhes em [Alunos](../alunos/alunos/)).
2. Para cadastrar manualmente, clique em **`+ Novo aluno`** e preencha nome, prontuário (`PE...`), CPF válido, data de nascimento (idade mínima de 14 anos) e turma obrigatória.
3. Para importar em lote, clique em **Cadastro em Lote (CSV)**, selecione a **Turma de Destino** e envie o arquivo `.csv` (separado por `,` ou `;`). Caso algum registro possua erro de validação, o assistente abre o formulário de correção interativa antes de finalizar o lote:

![Painel de Cadastro de Alunos em Lote via CSV](../img/telaalunos/lote_alunos.png)

### Disciplinas Optativas (`/cae/optativas`)
1. Acesse **Acadêmico → Optativas** (detalhes em [Optativas](../optativas/optativas/)).
2. Clique em **`+ Nova optativa`** para cadastrar disciplinas eletivas/optativas, definir a grade (sem sobreposição interna) e vincular estudantes ativos, evitando falsos alertas de atraso na portaria.

![Gestão de Disciplinas Optativas](../img/telaoptativas/telaoptativas.png)

---

## 3. Vinculação de Responsáveis e Permissões de Saída

### Vinculação de Responsáveis (`/cae/responsaveis`)
1. Acesse **Alunos → Responsáveis** (detalhes em [Responsáveis](../responsaveis/responsaveis/)).
2. Clique em **Selecionar aluno** para localizar um estudante ativo no modal de seleção e vincular um responsável existente ou cadastrar um novo (o campo **Telefone (opcional)** não é obrigatório e, quando preenchido, é normalizado automaticamente).

![Tela de Vinculação de Responsáveis](../img/telaresponsaveis/telaresponsaveis.png)

### Permissões de Saída (`/cae/permissoes`)
Tela para criar regras de liberação de saída (antecipada, almoço, dias específicos ou contraturno) para estudantes vinculados a responsáveis (detalhes em [Permissões](../permissoes/permissoes/)).

#### Fluxo animado: Criar permissão de saída
![Fluxo animado de criação de permissão de saída na CAE](../img/fluxos/cae-permissoes.gif)

#### Passo a passo
1. Acesse **Alunos → Permissões** (requer subrole `GERIR_PERMISSOES` ou perfil `CAE`/`ADMIN`).
2. Clique em **`+ Nova permissão`** no canto superior direito.
3. Selecione o **Aluno**, o **Responsável** vinculado e o **Ano letivo**.
4. Escolha uma predefinição rápida (ex.: **Almoço (Seg-Sex)**) ou configure manualmente os dias da semana e horários de liberação.
5. Clique em **Salvar permissão** — a regra passa a valer imediatamente na portaria.

---

## 4. Visitantes, Veículos e Eventos

### Visitantes (`/cae/visitantes`)
Cadastre visitantes externos (individualmente ou em lote via **CSV**), consulte históricos e gerencie permissões de acesso avulsas ou recorrentes (detalhes em [Visitantes](../visitantes/visitantes/)). O campo **Telefone de Contato (opcional)** pode ficar em branco e aceita 10 ou 11 dígitos quando preenchido.

![Gestão de Visitantes na CAE](../img/telavisitantes/telavisitantes.png)

### Veículos Autorizados (`/cae/veiculos`)
Cadastre placas autorizadas (padrão antigo `ABC-1234` ou Mercosul `ABC1D23`), cores e tipos de veículo, acompanhando em tempo real os veículos que estão no campus (detalhes em [Veículos](../veiculos/veiculos/)).

![Gestão de Veículos Autorizados na CAE](../img/telaveiculos/telaveiculos.png)

### Eventos Institucionais (`/cae/eventos`)
Crie eventos definindo data, horário, visitantes externos e estudantes ativos autorizados na portaria durante o período do evento (detalhes em [Eventos](../eventos/eventos/)).

![Lista de Eventos Institucionais na CAE](../img/telaeventos/telaeventos.png)

---

## 5. Salas e Análise de Reservas

### Cadastro de Salas (`/cae/salas`)
Gerencie salas de aula e laboratórios pelo botão **`+ Nova sala`**, informando sigla (até 4 caracteres), capacidade máxima, tipo de ambiente e tipo de lousa (detalhes em [Salas](../salas/salas/)).

![Gestão de Salas e Ambientes na CAE](../img/telasalas/telasalas.png)

### Gestão de Reservas (`/cae/reservas`)
1. Acesse **Salas → Reservas** (detalhes em [Reservas](../reservas/reservas/)).
2. Filtre por situação (**Pendentes**, **Aprovadas**, **Recusadas**, **Realocação** ou **Todas**).
3. Analise a disponibilidade da sala e clique em **Aprovar**, **Recusar** ou **Propor Realocação** — o docente solicitante será notificado por e-mail e pela Central de Notificações.

![Gestão de Reservas de Salas na CAE](../img/telareservas/gestao_reservas.png)

:::tip Solicitação pela própria CAE
A CAE também pode criar reservas em nome de docentes diretamente na tela `/professor/solicitar-sala`, selecionando um usuário com perfil **Professor** como solicitante.
:::

---

## 6. Relatórios Gerenciais, Ordenação e PDF Vetorial

Todos os relatórios da CAE possuem filtros rápidos de período (**Hoje**, **Últimos 7 dias**, **Este mês**), pesquisa textual, **ordenação em 3 estados** ao clicar nos cabeçalhos das colunas e exportação direta para PDF vetorial (**Imprimir / Salvar como PDF**). Detalhes completos em [Relatórios](../relatorios/relatorios/).

### Fluxo animado: Ordenação em 3 estados (`A-Z` → `Z-A` → `Padrão`) e Exportação em PDF

![Fluxo animado de ordenação por coluna e exportação em PDF nos relatórios](../img/fluxos/cae-relatorios-ordenacao-pdf.gif)

1. Clique uma vez no cabeçalho da coluna (ex.: `ALUNO`) para ordenar em **ordem crescente (`A-Z`)**.
2. Clique novamente para alternar para **ordem decrescente (`Z-A`)**.
3. Clique uma terceira vez para restaurar a **ordem padrão**.
4. Clique em **Imprimir / Salvar como PDF** para gerar o documento vetorial limpo para arquivamento ou envio.

### Os 5 Relatórios Disponíveis

| Relatório | Rota | Finalidade |
| :--- | :--- | :--- |
| **Atrasos** | `/cae/relatorios/atrasos` | Acompanhamento individual e ranking de atrasos por estudante e turma |
| **Entradas de Alunos** | `/cae/relatorios/entradas` | Histórico de entradas, tolerâncias e horários vagos/contraturno |
| **Saídas de Alunos** | `/cae/relatorios/saidas` | Histórico de saídas registradas, autorizações e responsáveis |
| **Visitantes** | `/cae/relatorios/visitantes` | Fluxo de entrada de visitantes externos no campus |
| **Veículos** | `/cae/relatorios/veiculos` | Total de movimentações, veículos no campus e saídas registradas |

![Ranking de atrasos com botão Ver relatório](../img/fluxos/cae-relatorio-atrasos-ranking.png)
