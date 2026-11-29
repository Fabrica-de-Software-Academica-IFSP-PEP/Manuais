---
title: "Operações de Portaria"
sidebar_position: 1
---

# Operações de Portaria

**Localização**: Alunos → Entrada / Saída de Aluno | Visitantes → Controle de Visitantes | Veículos → Consultar Veículos

---

## Visão Geral

O módulo de **Portaria** foi projetado para uso ágil e em tempo real pelos **Vigias** no controle de acesso ao campus. Todas as regras de negócio (tolerância de atraso, maioridade, permissões de saída, liberações da CAE, acessos de visitantes e veículos ativos) são avaliadas automaticamente pelo SACAE no momento da consulta.

### 1. Controle de Entrada de Alunos
Consulta o estudante por prontuário ou nome, cruza o horário atual com a grade semanal de aulas e optativas e indica imediatamente se a entrada é **Regular** ou com **Atraso** (calculando automaticamente os minutos de atraso acima da tolerância de 10 minutos).

![Controle de Entrada de Alunos](../../img/telaportaria/entrada_aluno.png)

### 2. Controle de Saída de Alunos
Valida automaticamente se o estudante está **Liberado / Autorizado** ou **Bloqueado** para deixar o campus com base em:
1. **Maioridade**: estudantes com 18 anos ou mais possuem saída livre.
2. **Liberação avulsa da CAE**: cobre qualquer horário autorizado.
3. **Permissão regular dos responsáveis**: válida nos blocos configurados (com tolerância de ±10 minutos).
4. **Término das aulas do dia**: saída liberada após a última aula da turma/optativa.

![Controle de Saída de Alunos](../../img/telaportaria/saida_aluno.png)

### 3. Controle de Entrada de Visitantes
Permite consultar visitantes por CPF (ou cadastrar rapidamente caso não existam), visualizar autorizações de acesso vigentes e registrar a entrada com motivo.

![Controle de Entrada de Visitantes](../../img/telaportaria/entrada_visitante.png)

### 4. Consulta e Movimentação de Veículos Autorizados
Permite buscar veículos pela placa, verificar se estão **Ativos** e registrar **Entrada** e **Saída** no estacionamento do campus com horário gerado automaticamente no servidor.

![Consulta de Veículos na Portaria](../../img/telaportaria/consulta_veiculos.png)
