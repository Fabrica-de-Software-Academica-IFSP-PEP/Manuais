---
title: Primeiros Passos
sidebar_position: 1
description: Como fazer login, navegar pelos módulos, usar atalhos Ctrl+K, notificações, alternar tema claro/escuro e gerenciar seu perfil no SACAE.
---

# Primeiros Passos

:::info Acesso inicial ao SACAE
Aprenda a autenticar-se no sistema, usar os cartões de atalho e a barra de navegação, consultar notificações, alternar entre tema claro e escuro e gerenciar sua conta em **Meu Perfil**.
:::

## 1. Tela de Login (`/login`)

1. Acesse a URL do SACAE no navegador (`/login`).
2. Informe seu **Login** (ou e-mail institucional) e sua **Senha**.
3. Clique no botão **ENTRAR**.
4. Após a autenticação, você será redirecionado automaticamente para o painel inicial (`/home`).

![Tela de login do SACAE com cursor no botão Entrar](../img/fluxos/primeiros-passos-login.png)

:::warning Sessão e Permissões
Caso tente acessar uma rota sem permissão para o seu perfil ou subrole, o sistema exibirá a tela **Acesso Negado** (`/acesso-negado`). Solicite a liberação ao Administrador ou à CAE (quando aplicável). Para o tutorial detalhado de autenticação, consulte o módulo [Login e Acesso](../login/login/).
:::

---

## 2. Painel Inicial, Atalhos e Navegação (`/home`)

O painel inicial reúne **cartões de atalho** para as ações mais frequentes do seu perfil, enquanto a **barra de navegação superior** (ou menu retrátil em telas móveis) organiza todos os módulos liberados (`Portaria`, `CAE`, `Professor` e `Administração`).

![Painel inicial do SACAE com atalhos e navegação](../img/fluxos/primeiros-passos-home.png)

| Elemento | Função |
| :--- | :--- |
| **Cartões de Atalho (`/home`)** | Acesso direto com 1 clique às funcionalidades principais do seu perfil |
| **Barra de Navegação** | Acesso organizado por módulos conforme o cargo e as subroles atribuídas à conta |
| **Atalhos (`Ctrl+K`)** | Busca rápida por teclado para saltar para qualquer tela liberada |
| **Sino de Notificações** | Alertas de solicitações de reserva pendentes, aprovadas, recusadas ou com proposta de realocação |
| **Alternância de Tema** | Alterna entre **Modo Claro** e **Modo Escuro** no menu do usuário |
| **Meu Perfil (`/perfil`)** | Edição de dados pessoais, envio de foto, consulta sob demanda das subroles e alteração de senha |

---

## 3. Atalhos Rápidos (`Ctrl+K`) e Central de Notificações

### Navegação rápida por teclado (`Ctrl+K`)
Em qualquer tela autenticada, pressione **`Ctrl+K`** (ou clique em **Atalhos** no menu do usuário), digite parte do nome da tela desejada e pressione `Enter` para navegar instantaneamente:

![Janela de atalhos rápidos aberta pelo comando Ctrl+K](../img/fluxos/primeiros-passos-atalhos.png)

### Central de Notificações
Clique no **ícone de sino** na barra superior para visualizar avisos recentes de reservas de sala e ir diretamente para a análise ou acompanhamento:

![Popover de notificações de solicitações de salas](../img/fluxos/primeiros-passos-notificacoes.png)

---

## 4. Alternância entre Tema Claro e Modo Escuro

Em ambientes com pouca iluminação (como guaritas no período noturno), ative o **Modo Escuro** pelo menu do usuário no canto superior direito:

![Alternância para o Modo Escuro](../img/fluxos/primeiros-passos-tema-escuro.png)

:::tip Preferência salva automaticamente
A escolha do tema é aplicada imediatamente em toda a interface e persistida no navegador, mantendo o contraste adequado em tabelas, formulários e botões.
:::

---

## 5. Meu Perfil (`/perfil`)

1. Abra o menu do usuário no canto superior direito e clique em **Meu Perfil**.
2. Confira seus dados cadastrais (nome, login, e-mail e cargo principal).
3. Para consultar suas permissões detalhadas (subroles), clique no botão **Ver permissões** (elas ficam recolhidas por padrão para manter a tela limpa e podem ser expandidas ou ocultadas quando desejar).
4. Para personalizar o avatar, clique em **Enviar foto** (formatos de imagem válidos até o limite permitido) ou escolha um avatar sugerido.
5. Para atualizar nome, e-mail ou alterar sua senha (informando a senha atual e a nova senha), clique em **Salvar alterações**.

![Tela Meu Perfil com opções de foto e botão Salvar alterações](../img/telaperfil/telaperfil.png)

:::info Segurança na Troca de Senha
Ao alterar a sua senha em **Meu Perfil**, tokens antigos são revogados automaticamente e sua sessão atual recebe um novo token válido sem exigir novo login manual.
:::
