---
name: aflume-connect-ops-report
description: >-
  Relatorio operacional somente leitura do Aflume Connect (conexoes de WhatsApp,
  fila de conversas, funcionamento do bot e execucoes do bot) via MCP
  aflume-connect do portal. Use quando o supervisor pedir status do Connect,
  tamanho da fila de atendimento ou saude do bot.
---
# Relatorio operacional do Connect (somente leitura)

Monte um retrato rapido do Connect do seu workspace usando o MCP **aflume-connect** (`https://portal.aflu.me/api/portal/mcp`).

- O acesso e feito por login no portal (OAuth). Nao e preciso nenhum token ou chave.
- O acesso ja fica limitado ao workspace que o supervisor escolheu ao autorizar. `organizationId` e `workspaceId` sao **opcionais**; se omitidos, o servidor usa o workspace autorizado. Um workspace diferente e recusado.
- Esta skill e **somente leitura**: nao chame ferramentas que alteram dados.

Se as ferramentas do MCP nao aparecerem, peca ao supervisor para conectar/autenticar o servidor `aflume-connect` no app (a tela de login do portal abre em `https://portal.aflu.me/oauth/authorize`).

## Fuso

Os horarios devolvidos pelo MCP vem em UTC. Mostre tudo no horario de **Brasilia** (`America/Sao_Paulo`).

## Passos

1. `list_connect_connections`: estado das conexoes de WhatsApp.
2. `list_connect_conversations` com a visao de fila (e `connectionId`, se o supervisor pedir): conversas aguardando atendimento humano.
3. `get_connect_bot_runtime`: configuracao, uso e situacao atual do bot.
4. Se o supervisor citar uma conversa: `list_connect_bot_runs` com `conversationId`.
5. Opcional: `list_connect_contacts` para volume ou amostra. Proteja dados pessoais: so mostre o telefone completo se o supervisor realmente precisar.
6. Entregue um relatorio curto, em portugues simples (pt-BR): conexoes, tamanho e amostra da fila, situacao do bot e, se pedido, as execucoes e avisos da conversa. Sem alteracoes.

## Ferramentas usadas (somente leitura)

- `list_connect_connections`
- `list_connect_conversations`
- `list_connect_contacts`
- `get_connect_bot_runtime`
- `list_connect_bot_runs`
