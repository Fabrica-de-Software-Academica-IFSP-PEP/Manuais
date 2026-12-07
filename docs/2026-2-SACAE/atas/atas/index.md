---
title: "Atas de Turno"
sidebar_position: 1
---

# Atas de Turno

**Localização**: Menu principal → Atas → Cadastrar Ata | Atas → Registro de Atas

---

## Visão Geral

O módulo de **Atas de Turno** substitui o livro físico de ocorrências da portaria. Durante o turno de trabalho, o vigia registra cada ocorrência com horário (`HH:MM`) e descrição, podendo salvar rascunhos ao longo do expediente e **publicar a ata** ao encerrar o plantão.

### Redação da Ata de Turno

![Tela de Cadastro de Ata de Turno](../../img/telaatas/cadastro_ata.png)

### Histórico e Consulta de Atas Publicadas

![Histórico de Atas Publicadas](../../img/telaatas/registro_atas.png)

## Regras de Integridade e Segurança
* **Imutabilidade após publicação**: depois de publicada, a ata não pode mais ser editada nem excluída (qualquer tentativa retorna erro de conflito).
* **Publicação obrigatória com conteúdo**: não é possível publicar uma ata sem ao menos uma ocorrência registrada.
* **Fechamento automático**: caso o vigia deixe uma ata com ocorrências em rascunho ao final do seu turno configurado, o sistema realiza o encerramento e a publicação automática com registro em log.
* **Exportação em PDF**: todas as atas publicadas podem ser visualizadas em detalhes e exportadas em PDF padronizado para anexação ao SUAP.
