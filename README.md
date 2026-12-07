# Angular plugin para Claude Code

Plugin que deixa sempre disponível no Claude Code:

- **Skills oficiais do Angular** ([angular/skills](https://github.com/angular/skills), licença MIT)
  - `angular-developer`: gera código Angular e dá orientação de arquitetura (signals, forms, DI, rotas, SSR, testes…)
  - `angular-new-app`: cria uma nova aplicação Angular com o CLI seguindo boas práticas
- **Servidor MCP do Angular CLI** (`npx -y @angular/cli mcp`)

As skills são sincronizadas automaticamente todo dia com o repositório oficial por um GitHub Action (`.github/workflows/sync-skills.yml`).

## Instalação

No Claude Code:

```
/plugin marketplace add <seu-usuario>/angular-claude-plugin
/plugin install angular@angular-tools
```

### Ativar automaticamente em um projeto (ou na nuvem)

Adicione ao `.claude/settings.json` do repositório (ou ao `~/.claude/settings.json` para todos os projetos):

```json
{
  "extraKnownMarketplaces": {
    "angular-tools": {
      "source": { "source": "github", "repo": "<seu-usuario>/angular-claude-plugin" }
    }
  },
  "enabledPlugins": {
    "angular@angular-tools": true
  }
}
```

## Requisitos

Node.js e npm (o MCP roda via `npx`) e acesso à internet.
