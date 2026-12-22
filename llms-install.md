# Installing Oriane (instructions for AI agents)

Oriane is a remote MCP server. There is nothing to clone, build or run locally.

## 1. Get the API key from the user

The user needs an Oriane API key:

1. Sign up at https://app.oriane.xyz/signup?utm_source=agent-kit&utm_medium=distribution.
2. Create a key at https://app.oriane.xyz/billing/subscription?tab=api&utm_source=agent-kit&utm_medium=distribution.

Ask the user to paste the key into the client's secret field or into the `ORIANE_APIKEY` environment variable. Never ask them to paste it into the chat, never print it, and never write it into a file that is committed.

Oriane is a paid service billed in credits. Tell the user before running searches or acquisitions. The `get_wallet_pricing` tool returns the current rates of their workspace.

## 2. Add the server

| Setting | Value |
| --- | --- |
| Name | `oriane` |
| Transport | Streamable HTTP |
| URL | `https://connect.oriane.xyz/mcp` |
| Header | `Authorization: Bearer <API key>` |

### Cline

`cline_mcp_settings.json`, with the key in place of the placeholder:

```json
{
  "mcpServers": {
    "oriane": {
      "type": "streamableHttp",
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer YOUR_ORIANE_APIKEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Leave `autoApprove` empty. Search and acquisition tools spend credits, so the user should approve each call.

### Claude Code

```sh
claude mcp add --transport http oriane https://connect.oriane.xyz/mcp \
  --header "Authorization: Bearer ${ORIANE_APIKEY}"
```

### Claude (web, desktop, mobile)

Settings → Connectors → Add custom connector. URL `https://connect.oriane.xyz/mcp`, no sign-in, and under **Request headers** add `Authorization` with the value `Bearer <your key>`.

### Codex

```sh
codex mcp add oriane --url https://connect.oriane.xyz/mcp --bearer-token-env-var ORIANE_APIKEY
```

It writes this to `~/.codex/config.toml`:

```toml
[mcp_servers.oriane]
url = "https://connect.oriane.xyz/mcp"
bearer_token_env_var = "ORIANE_APIKEY"
```

Then install the skill with `npx skills add oriane-xyz/agent-kit --skill oriane-search -a codex -g`. Do not install this repository as a Codex plugin: Codex drops the `Authorization` header of a plugin's MCP server, so the plugin connects without the API key.

### Cursor

`~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer ${env:ORIANE_APIKEY}" }
    }
  }
}
```

### VS Code / GitHub Copilot

`.vscode/mcp.json` (VS Code asks for the key once and stores it securely):

```json
{
  "inputs": [
    { "type": "promptString", "id": "oriane-api-key", "description": "Oriane API key", "password": true }
  ],
  "servers": {
    "oriane": {
      "type": "http",
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer ${input:oriane-api-key}" }
    }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json` (or install the whole kit: `gemini extensions install https://github.com/oriane-xyz/agent-kit`):

```json
{
  "mcpServers": {
    "oriane": {
      "type": "http",
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer $ORIANE_APIKEY" }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "oriane": {
      "serverUrl": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer ${env:ORIANE_APIKEY}" }
    }
  }
}
```

### Kiro

`~/.kiro/settings/mcp.json` (approve `ORIANE_APIKEY` under **Mcp Approved Env Vars**):

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer ${ORIANE_APIKEY}" }
    }
  }
}
```

### Kimi Code CLI

`~/.kimi-code/mcp.json`:

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "bearerTokenEnvVar": "ORIANE_APIKEY"
    }
  }
}
```

### Junie

`~/.junie/mcp/mcp.json`, with the key in place of the placeholder:

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer YOUR_ORIANE_APIKEY" }
    }
  }
}
```

### OpenCode

`opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "oriane": {
      "type": "remote",
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer {env:ORIANE_APIKEY}" },
      "enabled": true
    }
  }
}
```

### Kilo Code

`~/.config/kilo/kilo.jsonc` or `kilo.jsonc` in the project:

```json
{
  "mcp": {
    "oriane": {
      "type": "remote",
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer {env:ORIANE_APIKEY}" },
      "enabled": true
    }
  }
}
```

### Goose

`~/.config/goose/config.yaml` (Goose reads the key from the environment because it is listed in `env_keys`):

```yaml
extensions:
  oriane:
    name: Oriane
    type: streamable_http
    uri: https://connect.oriane.xyz/mcp
    headers:
      Authorization: Bearer ${ORIANE_APIKEY}
    env_keys:
      - ORIANE_APIKEY
    enabled: true
    timeout: 300
```

### Zed

`settings.json`:

```json
{
  "context_servers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer <your key>" }
    }
  }
}
```

### Hermes Agent

The profile's `config.yaml`, with `ORIANE_APIKEY` in the profile environment (or install the whole kit: `hermes plugins install oriane-xyz/agent-kit`):

```yaml
mcp_servers:
  oriane:
    url: https://connect.oriane.xyz/mcp
    headers:
      Authorization: "Bearer ${ORIANE_APIKEY}"
    trust: untrusted
```

### LM Studio, TypingMind and other `mcpServers` clients

Most other clients accept this block in their MCP settings. Put the key in place of the placeholder if the client does not expand environment variables:

```json
{
  "mcpServers": {
    "oriane": {
      "url": "https://connect.oriane.xyz/mcp",
      "headers": { "Authorization": "Bearer <your key>" }
    }
  }
}
```

### Docker Agent

```yaml
toolsets:
  - type: mcp
    remote:
      url: https://connect.oriane.xyz/mcp
      transport_type: streamable
      headers:
        Authorization: Bearer ${env.ORIANE_APIKEY}
```

Client formats change often. If a snippet is refused, check the client's current MCP documentation.

## 3. Verify

Call `get_workspace`. It is free and returns the workspace the key belongs to. A `401` means the key is wrong or revoked.

## 4. Install the skill

`skills/oriane-search/` teaches the agent how to search Oriane. It covers query patterns, filters, when to fetch named accounts and posts live, how to read results and how to link the contents it cites. If the client supports Agent Skills, copy that folder into its skills directory, or run `npx skills add oriane-xyz/agent-kit --skill oriane-search`.

Clients that install the server and the skill together from this repository:

| Client | Command |
| --- | --- |
| Claude Code | `/plugin install oriane --marketplace oriane-xyz/agent-kit`. The API key is asked when the plugin is enabled. |
| Grok Build | `grok plugin marketplace add oriane-xyz/agent-kit` |
| Gemini CLI | `gemini extensions install https://github.com/oriane-xyz/agent-kit` |
| Qwen Code | `qwen extensions install oriane-xyz/agent-kit` |
| Hermes Agent | `hermes plugins install oriane-xyz/agent-kit` |
| Factory Droid | `droid plugin marketplace add oriane-xyz/agent-kit`, then `droid plugin install oriane@agent-kit` |
| Kimi Code CLI | `/plugins install https://github.com/oriane-xyz/agent-kit` |
| Kiro | Powers → Import power from GitHub → `https://github.com/oriane-xyz/agent-kit` |
| Devin | Customize → Plugins → add from repository `oriane-xyz/agent-kit` |
| Cursor | Install Oriane from the Cursor Marketplace. The API key is asked during install. |
| Google Antigravity | Install Oriane from the Marketplace, or run `agy plugin install` on this repository. The API key is asked before the plugin is enabled. |
| OpenClaw | `openclaw plugins install` from a checkout of this repository, or the `oriane-search` skill alone from ClawHub |
| Claude (web, desktop, mobile) | Custom connector (section 2), and the skill from the Claude directory or `oriane-search.zip` from the latest release |

## 5. Use Oriane from code

When the user wants Oriane inside their own agent or app, connect any Streamable HTTP MCP client to `https://connect.oriane.xyz/mcp` with the header `Authorization: Bearer <API key>`, read from the `ORIANE_APIKEY` environment variable. Give the agent the content of `skills/oriane-search/SKILL.md` as instructions. `MODEL` stands for the model the user chose. Framework APIs change often, so check the installed version if a name has changed.

### OpenAI Agents SDK (Python)

```python
import asyncio, os
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

async def main():
    async with MCPServerStreamableHttp(
        name="oriane",
        params={"url": "https://connect.oriane.xyz/mcp", "headers": {"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"}},
    ) as oriane:
        agent = Agent(name="Social researcher", instructions=open("skills/oriane-search/SKILL.md").read(), mcp_servers=[oriane])
        print((await Runner.run(agent, "Find TikToks over 1M views that talk about matcha")).final_output)

asyncio.run(main())
```

### LangChain / LangGraph (Python)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient
from langchain.agents import create_agent

async def build_agent():
    client = MultiServerMCPClient({"oriane": {
        "transport": "streamable_http",
        "url": "https://connect.oriane.xyz/mcp",
        "headers": {"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"},
    }})
    return create_agent(MODEL, await client.get_tools(), system_prompt=open("skills/oriane-search/SKILL.md").read())
```

### Pydantic AI (Python)

```python
import os
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerStreamableHTTP

oriane = MCPServerStreamableHTTP("https://connect.oriane.xyz/mcp", headers={"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"})
agent = Agent(MODEL, toolsets=[oriane], instructions=open("skills/oriane-search/SKILL.md").read())
```

### Google ADK (Python)

```python
import os
from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool import McpToolset, StreamableHTTPConnectionParams

root_agent = LlmAgent(model=MODEL, name="social_researcher", instruction=open("skills/oriane-search/SKILL.md").read(), tools=[
    McpToolset(connection_params=StreamableHTTPConnectionParams(
        url="https://connect.oriane.xyz/mcp", headers={"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"},
    )),
])
```

### Strands Agents (Python)

```python
import os
from mcp.client.streamable_http import streamablehttp_client
from strands import Agent
from strands.tools.mcp import MCPClient

oriane = MCPClient(lambda: streamablehttp_client("https://connect.oriane.xyz/mcp", headers={"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"}))
with oriane:
    Agent(model=MODEL, tools=oriane.list_tools_sync(), system_prompt=open("skills/oriane-search/SKILL.md").read())("Find TikToks over 1M views that talk about matcha")
```

### CrewAI (Python)

```python
import os
from crewai import Agent
from crewai_tools import MCPServerAdapter

params = {"url": "https://connect.oriane.xyz/mcp", "transport": "streamable-http", "headers": {"Authorization": f"Bearer {os.environ['ORIANE_APIKEY']}"}}
with MCPServerAdapter(params) as tools:
    researcher = Agent(role="Social researcher", goal="Find social content with Oriane", backstory=open("skills/oriane-search/SKILL.md").read(), tools=tools)
```

### Vercel AI SDK (TypeScript)

```ts
import { createMCPClient } from "@ai-sdk/mcp";
import { generateText, stepCountIs } from "ai";
import { readFileSync } from "node:fs";

const oriane = await createMCPClient({
  transport: { type: "http", url: "https://connect.oriane.xyz/mcp", headers: { Authorization: `Bearer ${process.env.ORIANE_APIKEY}` } },
});
const { text } = await generateText({
  model: MODEL,
  system: readFileSync("skills/oriane-search/SKILL.md", "utf8"),
  tools: await oriane.tools(),
  stopWhen: stepCountIs(8),
  prompt: "Find TikToks over 1M views that talk about matcha",
});
await oriane.close();
```

### Mastra (TypeScript)

```ts
import { Agent } from "@mastra/core/agent";
import { MCPClient } from "@mastra/mcp";
import { readFileSync } from "node:fs";

const mcp = new MCPClient({ servers: { oriane: {
  url: new URL("https://connect.oriane.xyz/mcp"),
  requestInit: { headers: { Authorization: `Bearer ${process.env.ORIANE_APIKEY}` } },
} } });
export const researcher = new Agent({ name: "Social researcher", instructions: readFileSync("skills/oriane-search/SKILL.md", "utf8"), model: MODEL, tools: await mcp.listTools() });
```

### Other frameworks and REST

Microsoft Agent Framework, Semantic Kernel, Agno, Haystack and most other frameworks have a Streamable HTTP MCP tool. Give it the URL and the header above. Without MCP, the same features are available over REST at `https://connect.oriane.xyz/rest` with the same header. The reference is at https://connect.oriane.xyz/rest/docs.
