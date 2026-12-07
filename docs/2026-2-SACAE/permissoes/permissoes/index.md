---
title: "Permissões de Saída"
sidebar_position: 1
---

# Permissões de Saída

**Localização**: Menu principal → Alunos → Permissões de Saída

---

## Visão Geral

O módulo de **Permissões de Saída** registra as autorizações regulares assinadas pelos responsáveis legais que permitem a estudantes **menores de 18 anos** deixarem o campus em horários específicos (como janelas livres entre aulas).

Na [Portaria](../../portaria/portaria/), o SACAE consulta automaticamente essa permissão para liberar ou bloquear a saída do aluno em tempo real, respeitando a tolerância de **10 minutos antes do início e 10 minutos após o término** do bloco autorizado.

![Listagem de Permissões de Saída](../../img/telapermissoes/telapermissoes.png)

## Regras de Negócio
* **Relação 1:1 por estudante**: cada aluno ativo pode possuir no máximo uma permissão cadastrada (para alterar horários, basta editar a permissão existente).
* **Proteção contra colisão com aulas regulares**: horários ocupados pelas aulas da turma do estudante ficam bloqueados na grade; caso a turma seja alterada posteriormente, eventuais colisões são removidas automaticamente.
* **Vigência anual para menores**: ao mudar o ano letivo, permissões de estudantes menores de idade com ano anterior expiram automaticamente.
* **Inativação automática**: se o aluno for marcado como inativo, sua permissão também é inativada.
