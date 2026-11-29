---
title: "Tutoriais: Operações de Portaria"
sidebar_position: 2
---

# Tutoriais: Operações de Portaria

**Localização**: Menus Alunos, Visitantes e Veículos (perfil Vigia)

---

## Como Registrar a Entrada de um Aluno

1. Acesse **Alunos → Entrada de Aluno**.
2. Informe o **prontuário** (ex.: `PE301451X`) ou pesquise pelo nome do aluno ativo.
3. O sistema exibirá os dados do estudante, sua turma e se o horário atual caracteriza entrada **Regular** ou **Atraso** (com a quantidade de minutos calculada).
4. Clique em **Confirmar Entrada**.
   * **Atenção:** o sistema impede o registro de duas entradas consecutivas no mesmo dia sem uma saída intermediária.

![Tela de Entrada de Aluno](../../img/telaportaria/entrada_aluno.png)

### Demonstração animada: Entrada de aluno e bloqueio de duplicidade

![Fluxo animado da entrada de alunos](../../img/fluxos/vigia-entrada-aluno.gif)

![Bloqueio de entrada duplicada na portaria](../../img/fluxos/vigia-entrada-duplicada.gif)

---

## Como Registrar a Saída de um Aluno

1. Acesse **Alunos → Saída de Aluno**.
2. Busque o estudante pelo prontuário ou nome.
3. Verifique o resultado da validação automática:
   * **Liberado / Autorizado**: clique em **Confirmar Saída** para registrar o horário.
   * **Bloqueado (menor sem autorização)**: a saída normal não é permitida; o vigia pode registrar a tentativa bloqueada para histórico e orientar o estudante a procurar a CAE.
   * **Segurança de horário**: o backend aceita apenas registros dentro de uma margem de **±10 minutos** do horário atual do servidor.

![Tela de Saída de Aluno](../../img/telaportaria/saida_aluno.png)

---

## Como Registrar a Entrada de um Visitante

1. Acesse **Visitantes → Controle de Visitantes**.
2. Digite o **CPF** do visitante.
3. Se o visitante já possuir **Autorização de Acesso vigente** (como Responsável Legal ou evento), selecione o cartão correspondente ou escolha **Entrada Avulsa / Novo Motivo**.
4. Informe o **Motivo da entrada** *(obrigatório, até 60 caracteres)* e clique em **Registrar Entrada**.

![Tela de Controle de Visitantes](../../img/telaportaria/entrada_visitante.png)

---

## Como Registrar Entrada e Saída de Veículos

1. Acesse **Veículos → Consultar Veículos**.
2. Pesquise pela **placa** do veículo autorizado.
3. Clique em **Registrar Entrada** para veículos ativos sem movimentação em aberto.
4. Quando o veículo deixar o campus, clique em **Registrar Saída** na mesma linha.

![Tela de Consulta de Veículos](../../img/telaportaria/consulta_veiculos.png)
