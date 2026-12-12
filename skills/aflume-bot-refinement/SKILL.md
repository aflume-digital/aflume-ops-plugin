---
name: aflume-bot-refinement
description: >-
  Loop de refinamento do bot do Aflume Connect via MCP aflume-connect do portal
  (inspecionar conversas e execucoes, editar rascunho e artefatos, publicar so
  depois de confirmacao do supervisor). Use quando o supervisor pedir ajuste de
  personalidade, regras, fontes ou respostas do bot.
---
# Refinamento do bot do Connect

Use o MCP **aflume-connect** (`https://portal.aflu.me/api/portal/mcp`).

- O acesso e feito por login no portal (OAuth). Nao e preciso nenhum token ou chave.
- O acesso ja fica limitado ao workspace escolhido na autorizacao. `organizationId` e `workspaceId` sao **opcionais**; se omitidos, o servidor usa o workspace autorizado.
- O que voce pode fazer segue o seu papel no workspace. Se as ferramentas de escrita nao aparecerem, seu acesso e somente leitura: pare nas etapas de inspecao e explique isso ao supervisor.
- Nunca envie mensagens a clientes, faca upload de midia, marque conversas como lidas, assuma ou encerre conversas, altere elegibilidade de contatos ou mexa nas conexoes de WhatsApp.

Se as ferramentas do MCP nao aparecerem, peca ao supervisor para conectar/autenticar o servidor `aflume-connect` no app (a tela de login do portal abre em `https://portal.aflu.me/oauth/authorize`).

## Fuso

Mostre horarios no horario de **Brasilia** (`America/Sao_Paulo`).

## Loop

1. **Inspecionar conversas e execucoes**
   - `get_connect_conversation_history`: conversa completa (nunca marca como lida).
   - `get_connect_bot_run`: o que o bot consultou, as evidencias, as respostas e o contexto recebido.
   - Opcional: `get_connect_message_media`, `get_connect_contact_memory`, `list_connect_bot_runs`.
2. **Inspecionar configuracao e artefatos**
   - `get_connect_bot_configuration` (`which: published` e `which: draft`; pedir o rascunho nao cria um).
   - `list_connect_bot_configuration_history`, `get_connect_bot_draft_session`, `list_connect_bot_actions`.
   - `get_connect_bot_source_budget`, `get_connect_bot_eligibility` (somente leitura).
   - `list_workspace_artifacts`, `get_workspace_artifact`, `list_workspace_artifact_records`, `get_workspace_artifact_record`.
3. **Editar (somente se houver acesso de escrita)**
   - Artefatos: `update_workspace_artifact_document`, `upsert_workspace_artifact_record`.
   - Rascunho do bot: `save_connect_bot_draft`, `link_connect_bot_draft_source`, `unlink_connect_bot_draft_source`.
   - Sempre envie o `expectedRevision` / `expectedVersion` atual; se houver conflito, recarregue e tente de novo.
4. **Revisar e publicar**
   - Mostre ao supervisor, em linguagem simples, o que muda entre o rascunho e a versao publicada.
   - **Peca confirmacao explicita** antes de `publish_connect_bot_configuration`.
   - Para desfazer com seguranca: `restore_connect_bot_configuration_to_draft` (copia uma versao publicada para o rascunho; nao publica sozinho).
   - Arquivar registro: `archive_workspace_artifact_record` (acao destrutiva; confirme antes).

## Ferramentas de escrita

- `save_connect_bot_draft`
- `link_connect_bot_draft_source` / `unlink_connect_bot_draft_source`
- `publish_connect_bot_configuration`
- `restore_connect_bot_configuration_to_draft`
- `update_workspace_artifact_document`
- `upsert_workspace_artifact_record`
- `archive_workspace_artifact_record`
