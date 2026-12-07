---
title: "Acesso ao Sistema — Visão Geral"
sidebar_label: "Visão Geral"
sidebar_position: 1
---

# Tela de Login

## Visão Geral

A tela de login (`/login`) é o ponto de entrada para os usuários autenticados do **Sistema de Gestão Nutricional (SGN)**. Todas as rotinas internas de gestão são protegidas por autenticação via token JWT — apenas as páginas de consulta pública de cardápio (`/cardapio-semanal` e `/cardapio-alunos/:id`) funcionam sem login.

![Tela de login do SGN](../../img/telalogin/telalogin.png)

## Elementos da Interface

- **Identidade visual**: logotipo **SGN** e imagem ilustrativa de alimentação saudável.
- **Campo Prontuário**: identificação institucional do usuário cadastrado no sistema.
- **Campo Senha**: senha de acesso, com opção **Mostrar Senha** para conferência durante a digitação.
- **Botão Entrar**: valida as credenciais e redireciona para o dashboard (`/home`) ou para a rota protegida solicitada anteriormente.
- **Link "Esqueceu a senha?"**: direciona para a página de recuperação por e-mail (`/forgot-password`).

## Controle de Sessão

- Se a sessão expirar ou o token deixar de ser válido, o SGN redireciona automaticamente para `/login` exibindo um aviso de sessão expirada.
- Após o novo login, o usuário retorna para a tela inicial ou para a página que estava tentando acessar.

:::tip[Próximos passos]
- Veja o passo a passo em [Efetuar Login](../tutorial-login/index.md).
- Caso tenha esquecido sua senha, siga [Recuperar Senha](../tutorial-recuperar-senha/index.md).
:::
