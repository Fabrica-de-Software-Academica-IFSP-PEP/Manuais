---
title: "Veículos Autorizados"
sidebar_position: 1
---

# Veículos Autorizados

**Localização**: Menu principal → Veículos → Gerenciar Veículos (CAE) | Veículos → Consultar Veículos (Portaria)

---

## Visão Geral

O módulo de **Veículos Autorizados** controla quais veículos possuem permissão para acessar o estacionamento interno do campus. A CAE realiza o cadastro e o controle de status (**Ativo / Inativo**), enquanto a [Portaria](../../portaria/portaria/) consulta placas em tempo real e registra entradas e saídas.

![Listagem de Veículos Autorizados](../../img/telaveiculos/telaveiculos.png)

## Regras de Validação
* **Placa**: obrigatória, única e no formato brasileiro tradicional (`AAA-9999`) ou Mercosul (`AAA9A99`), convertida automaticamente para maiúsculas.
* **Tipo**: obrigatório, restrito às categorias padronizadas: **Carro**, **Moto**, **Caminhonete**, **Caminhão**, **Van**, **Ônibus** ou **Outro**.
* **Cor**: obrigatória (até 10 caracteres).
* **Status Ativo/Inativo**: veículos inativos não podem ter entrada registrada na portaria.
