# GitHub
O MCP oficial do GitHub roda na nuvem (servidor remoto), então não é preciso instalar nada localmente: basta um token e a configuração no claude.

Passo a passo, baseado no [repositório oficial](https://github.com/github/github-mcp-server):
- Criar um [Personal Access Token](https://github.com/settings/tokens) para o seu agente. Se for um token classic, marque os escopos `repo`, `read:org` e `project` (este último só se for mexer em GitHub Projects).
- Adicionar a seguinte configuração do MCP ao seu ~/.claude.json:
```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer your_github_token",
        "X-MCP-Toolsets": "repos,issues,projects"
      }
    }
  }
}
```
  Ou, pelo terminal, o mesmo resultado:
```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  --header "Authorization: Bearer your_github_token" \
  --header "X-MCP-Toolsets: repos,issues,projects"
```
- Reiniciar o claude e conferir com `/mcp` se o servidor `github` aparece como conectado.

#### Toolsets
O header `X-MCP-Toolsets` limita quais grupos de ferramentas o agente enxerga. Quanto menos ferramentas, menos contexto gasto e menos chance de o agente usar a errada. Alguns úteis:
- `repos`: arquivos, branches, commits
- `issues`: criar, ler e comentar issues
- `pull_requests`: abrir, revisar e comentar PRs
- `projects`: GitHub Projects (quadros)
- `actions`: workflows e logs de CI

Sem o header, o servidor carrega o conjunto padrão. A lista completa está no repositório oficial.

#### Exemplos de uso
No seu prompt:
- "Crie issues no repositório para cada task definida em docs/tasks/"
- "Crie um projeto no GitHub e adicione as issues abertas nele"
- "Por que o último workflow da branch main falhou?"
- "Liste os PRs abertos que estão aguardando minha revisão"
