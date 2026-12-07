# Esteio Cloud para agentes

Conecte a [Esteio Cloud](https://esteio.cloud) ao Claude Code, ao claude.ai, ao Cursor, ao VS Code ou ao Codex. O
agente cria projetos, faz deploy do GitHub, de imagens Docker e de apps em um clique, adiciona bancos, configura
variáveis e domínios, lê logs e métricas, e acompanha cada deploy até ficar ativo.

Este repositório tem o plugin `esteio` para o Claude Code: o servidor MCP remoto (`https://esteio.cloud/api/mcp`,
login por OAuth) e a skill `use-esteio`, que ensina o agente a trabalhar com a Esteio do jeito certo.

Documentação completa: https://esteio.cloud/docs/agentes

## Instalar no Claude Code (plugin)

```
/plugin marketplace add esteiocloud/esteio-agent
/plugin install esteio@esteio-agent
```

Depois rode `/mcp`, escolha `esteio` e faça login. O navegador abre a tela de consentimento da Esteio, onde você
escolhe o workspace, o projeto, os ambientes, o escopo e por quanto tempo o acesso vale.

## Só o servidor MCP, sem o plugin

Com OAuth (recomendado):

```
claude mcp add --transport http esteio https://esteio.cloud/api/mcp
```

Com uma chave de API (`esk_…`), criada em **Configurações do workspace → Agentes e API**:

```
claude mcp add --transport http esteio https://esteio.cloud/api/mcp --header "Authorization: Bearer $ESTEIO_API_KEY"
```

Guarde a chave em uma variável de ambiente. Não coloque a chave em arquivos do repositório.

## claude.ai

Em **Configurações → Conectores → Adicionar conector personalizado**, informe a URL
`https://esteio.cloud/api/mcp` e conecte. O login é o mesmo OAuth, com a mesma tela de consentimento.

## Cursor, VS Code, Codex e outros

Qualquer cliente MCP com HTTP (Streamable HTTP) e OAuth funciona com a mesma URL.

Cursor (`~/.cursor/mcp.json` ou `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "esteio": { "url": "https://esteio.cloud/api/mcp" }
  }
}
```

VS Code (`.vscode/mcp.json`):

```json
{
  "servers": {
    "esteio": { "type": "http", "url": "https://esteio.cloud/api/mcp" }
  }
}
```

Codex (`~/.codex/config.toml`), depois `codex mcp login esteio`:

```toml
[mcp_servers.esteio]
url = "https://esteio.cloud/api/mcp"
```

Cliente sem OAuth? Use uma chave de API no cabeçalho `Authorization: Bearer esk_…`, lida de uma variável de
ambiente.

## Segurança

- **Escopo mínimo.** Cada acesso vale para um workspace e pode ser limitado a um projeto e a ambientes
  específicos, com escopo `read`, `deploy` ou `admin`. O agente nem enxerga as ferramentas fora do escopo.
- **Tudo expira.** Chaves têm validade obrigatória. No OAuth, você escolhe a duração no consentimento.
- **Aprovação no servidor.** Por padrão, ações destrutivas (excluir serviço, ambiente, projeto ou domínio,
  criar ambiente) não rodam direto: viram um pedido que um owner ou admin aprova no painel. Quem decide é o
  servidor, não o agente nem o plugin. O workspace pode exigir aprovação para toda alteração.
- **Segredos fora do modelo.** Valores de variáveis secretas aparecem mascarados, e os logs saem sem os
  segredos do serviço, a menos que você libere a leitura de segredos para aquele acesso.
- **Auditoria.** Cada ação fica no log de auditoria do workspace, com o nome da pessoa e do agente.
- **Nada fica de fora do seu controle.** Conta, cobrança, membros, chaves e GitHub nunca são acessíveis por
  agentes. Este plugin não tem hooks de aprovação automática.

## Revogar

Em **Configurações do workspace → Agentes e API**, revogue o token ou a conexão OAuth. Vale na hora. No Claude
Code, `/mcp` → `esteio` → limpar autenticação remove o login local.

## English

Esteio Cloud is a Brazilian PaaS (São Paulo region, billed in BRL). This repo is a Claude Code plugin
marketplace with one plugin, `esteio`: the remote MCP server `https://esteio.cloud/api/mcp` (OAuth 2.1 with PKCE,
or an `esk_…` API key as a Bearer header) and the `use-esteio` skill.

```
/plugin marketplace add esteiocloud/esteio-agent
/plugin install esteio@esteio-agent
```

Or without the plugin: `claude mcp add --transport http esteio https://esteio.cloud/api/mcp`. In claude.ai, add
a custom connector with the same URL. Access is scoped to one workspace (optionally one project and some
environments) with `read`, `deploy` or `admin`; credentials always expire; destructive actions wait for a
human approval enforced by the server; secret values stay redacted unless explicitly allowed; every action is
audited with the agent's name. Revoke under Workspace settings → Agentes e API.

Docs: https://esteio.cloud/docs/agentes · License: MIT
