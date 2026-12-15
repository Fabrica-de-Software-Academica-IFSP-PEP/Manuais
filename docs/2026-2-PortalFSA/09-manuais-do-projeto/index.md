---
title: "Manuais do projeto"
---

# Manuais do projeto

**Localização**: Projetos → abrir o projeto → aba **Manuais**

* * *

## Visão geral

A aba reúne os três manuais do projeto. Os manuais são do projeto, não da edição: cada turma continua o que a anterior deixou.

| Manual | Para quem | Onde fica |
|---|---|---|
| **Manual do Sistema** | Desenvolvedores: arquitetura e código. | Um link, em geral para o repositório do projeto. |
| **Manual de Implantação** | Quem instala e publica o sistema. | Um link, em geral para o repositório do projeto. |
| **Manual do Usuário** | Quem usa o sistema. | No repositório de manuais da fábrica, no GitHub. O portal mostra o que está lá. |

## Manual do Sistema e Manual de Implantação

1.  No cartão do manual, clique em **Adicionar link**.
2.  Cole o endereço e salve. O cartão passa a mostrar **Abrir ↗**, que abre o manual numa nova aba.

Para trocar o endereço, use o lápis no canto do cartão. Informam os links os orientadores, o professor da disciplina e a coordenação.

## Manual do Usuário

O Manual do Usuário de todos os sistemas da fábrica fica num só lugar: o repositório [Manuais](https://github.com/Fabrica-de-Software-Academica-IFSP-PEP/Manuais), publicado no [site de manuais](https://fabrica-de-software-academica-ifsp-pep.github.io/Manuais/). O portal não guarda uma cópia: ele lê o manual de lá e o mostra no projeto, na página **Manuais do Usuário** do site público e no botão **Manual** da página da fábrica.

### Como escrever o manual

A equipe escreve o manual em Markdown, numa pasta própria dentro de `docs/` do repositório de manuais, como `docs/2026-2-NomeDoSistema`. O passo a passo (fork, pasta, imagens e Pull Request) está no README do repositório. As mudanças entram por **Pull Request**: o histórico de versões fica no GitHub.

### Como abrir o Manual do Usuário no projeto

No cartão **Manual do Usuário**, clique em **Abrir**. O painel abaixo dos cartões mostra a pasta vinculada no repositório de manuais e o sumário do manual. O selo do cartão diz **Disponível** quando a pasta está vinculada.

[![Aba Manuais](../img/manuais/aba-manuais.png)](../img/manuais/aba-manuais.png)

### Como vincular o projeto ao manual

1.  No fim do painel, em **Pasta no repositório de manuais**, escolha a pasta do sistema em `docs/`. Se o portal reconhecer a pasta pelo nome do projeto, ele sugere qual é.
2.  Clique em **Salvar vínculo**. Para desfazer, escolha **Sem manual vinculado** e salve.

Vinculam a pasta a equipe da edição em curso (alunos aceitos na equipe), os orientadores, o professor da disciplina e a coordenação. Uma pasta só pode estar vinculada a um projeto ativo por vez: se outro projeto já usa a pasta, o portal avisa qual é e não grava.

Uma pasta que ainda não entrou na branch principal do repositório aparece como **aguardando publicação**. O manual surge no portal assim que o Pull Request é aceito.

### Como ler e atualizar

Com o manual vinculado, o painel mostra a pasta, quantas páginas, seções e imagens o manual tem, quando foi sincronizado e o sumário. Use **Ler no portal** ou clique numa página do sumário para ler no portal, ou use **Site oficial ↗** e **Editar no GitHub ↗**.

[![Painel do Manual do Usuário](../img/manuais/painel-do-manual.png)](../img/manuais/painel-do-manual.png)

O portal confere o repositório sozinho a cada 30 minutos. Depois de um Pull Request aceito, **Atualizar agora** traz a versão nova sem esperar. O botão aparece para a equipe da edição em curso, os professores e a coordenação, e o painel se atualiza sem recarregar a página.

⚠️ **Importante**: depois de uma atualização, o botão fica bloqueado por 60 segundos para todos, com a contagem regressiva no próprio botão ("Aguarde 45s"). Cada aluno pode atualizar até 3 vezes a cada 15 minutos; passando disso, o portal pede para aguardar a atualização automática.

💡 **Dica**: se o GitHub estiver fora do ar, o portal continua mostrando a última cópia que guardou e avisa que ela pode estar desatualizada.
