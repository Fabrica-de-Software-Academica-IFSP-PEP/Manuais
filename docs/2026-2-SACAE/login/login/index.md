---
title: "Tela de Login"
sidebar_position: 1
---

# Tela de Login

## Visão Geral

A tela de login é o ponto de entrada único do **SACAE**. Todos os perfis de usuário (**Administrador**, **CAE**, **Vigia** e **Professor**) acessam o sistema pela mesma tela, sendo automaticamente direcionados ao painel correspondente às suas permissões após a autenticação.

![Tela de Login do SACAE](../../img/telalogin/telalogin.png)

## Características da Interface

### Área de Autenticação (à esquerda)
* **Campo Email ou Login**: aceita tanto o **login de acesso** (ex.: `admin`) quanto o **e-mail institucional** cadastrado (`nome@ifsp.edu.br`).
* **Campo Senha**: campo protegido com botão de olho para **mostrar ou ocultar** os caracteres digitados.
* **Botão ENTRAR**: valida as credenciais no servidor e inicia a sessão autenticada.
* **Mensagens de erro amigáveis**: em caso de credenciais incorretas, o sistema exibe um alerta claro acima do formulário sem expor informações sensíveis.

### Segurança de Sessão
* As credenciais são trafegadas com autenticação baseada em **token JWT** assinado digitalmente e renovação segura por cookie `HttpOnly`.
* Ao alterar sua senha na tela **Meu Perfil**, todas as demais sessões abertas em outros dispositivos ou abas são encerradas imediatamente por segurança.

---

**Dica:** Caso esqueça sua senha de acesso, solicite a redefinição a um usuário **Administrador** (ou à CAE, no caso de contas de vigias).
