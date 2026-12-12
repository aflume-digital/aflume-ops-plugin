# Aflume Connect — plugin para supervisores

Plugin com o **MCP do Aflume Connect** e duas skills para supervisores de workspace. Funciona no **Cursor**, no **Claude Code** e no **Codex**.

- **MCP:** `https://portal.aflu.me/api/portal/mcp` (servidor `aflume-connect`)
- **Login:** OAuth 2.1 com PKCE. Não é preciso token, chave ou variável de ambiente.
- Na primeira conexão, abre a tela `https://portal.aflu.me/oauth/authorize`: você faz o login normal do portal (com MFA), escolhe **um** workspace onde é supervisor e clica em **Autorizar**.
- O acesso fica limitado a esse workspace e segue o seu papel nele (leitura, ou leitura e escrita). Se você perder o acesso de supervisor, a conexão para de funcionar.

## Skills

| Skill | Para que serve |
| --- | --- |
| `aflume-connect-ops-report` | Relatório rápido, só de leitura: conexões de WhatsApp, fila de atendimento e situação do bot. |
| `aflume-bot-refinement` | Ajustar o bot: ver conversas e respostas, editar o rascunho e os artefatos, e publicar só depois da sua confirmação. |

## Instalação

### Cursor

O Cursor lê o formato aberto **Agent Plugins** (`plugin.json` + `mcp.json` na raiz).

1. **Pela pasta local (teste):** copie este repositório para `~/.cursor/plugins/local/aflume-ops` (a pasta precisa ter o `plugin.json` na raiz). Reinicie o Cursor ou rode **Developer: Reload Window** e confira em **Customize** se as skills e o servidor `aflume-connect` aparecem.
2. **Por um marketplace de equipe:** um admin importa `https://github.com/aflume-digital/aflume-ops-plugin` em **Dashboard → Plugins & MCPs → Team marketplaces → Import from a repository**. Depois cada pessoa instala em **Customize**.

Ao usar o `aflume-connect` pela primeira vez, o Cursor pede para autenticar: conclua o login no portal.

### Claude Code

Dentro do Claude Code:

```
/plugin marketplace add aflume-digital/aflume-ops-plugin
/plugin install aflume-ops@aflume-ops
```

Ou no terminal:

```
claude plugin marketplace add aflume-digital/aflume-ops-plugin
claude plugin install aflume-ops@aflume-ops
```

Depois abra `/mcp`, escolha o servidor do plugin (`plugin:aflume-ops:aflume-connect`) e faça a autenticação. Para testar uma cópia local: `claude --plugin-dir ./aflume-ops-plugin`.

### Codex

```
codex plugin marketplace add aflume-digital/aflume-ops-plugin
codex plugin add aflume-ops@aflume-ops
```

Ou, dentro do Codex, digite `/plugins`, escolha o marketplace **Aflume Connect** e instale. Inicie uma nova sessão depois de instalar.

Se o servidor pedir login, rode `codex mcp login aflume-connect` (o nome pode aparecer com o prefixo do plugin) e conclua o login no portal.

## Estrutura

```
plugin.json                      Agent Plugins (Cursor, Codex) — manifesto
mcp.json                         Agent Plugins — MCP remoto (streamable-http)
.mcp.json                        Claude Code e Codex (compatibilidade) — mesmo MCP
.claude-plugin/plugin.json       Claude Code — manifesto
.claude-plugin/marketplace.json  Claude Code — marketplace
.codex-plugin/plugin.json        Codex — manifesto de compatibilidade
.agents/plugins/marketplace.json Codex — marketplace
skills/                          Skills compartilhadas pelos três
```

## Licença

MIT. Veja [LICENSE](LICENSE).
