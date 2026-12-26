# mlclustering MCP

Public companion for the hosted [mlclustering.com](https://www.mlclustering.com) Model Context Protocol server. The main SaaS repository stays private. This repo publishes the agent skill, registry metadata, client setup, and example CSV prompts.

- Docs: [https://www.mlclustering.com/docs/mcp](https://www.mlclustering.com/docs/mcp)
- Skill: [`skills/mlclustering/SKILL.md`](skills/mlclustering/SKILL.md)
- Registry metadata: [`server.json`](server.json)
- Hosted Streamable HTTP endpoint: `https://ml-mcp-hgwfutt4ja-uc.a.run.app/mcp`

Cursor and Claude Desktop use Clerk PKCE OAuth as the primary 1-click flow. A personal access token from [Account](https://www.mlclustering.com/account) is the fallback when Sign In cannot complete. Google Gemini uses that personal access token. ChatGPT has no first-party mlclustering plugin.

## Cursor (hosted OAuth)

Add to `.cursor/mcp.json` or Cursor Settings → MCP, then click **Sign In** when prompted. If Sign In cannot complete, create a personal access token on Account and send `Authorization: Bearer <PAT>` to the hosted URL.

```json
{
  "mcpServers": {
    "mlclustering": {
      "url": "https://ml-mcp-hgwfutt4ja-uc.a.run.app/mcp"
    }
  }
}
```

## Claude Desktop (hosted OAuth)

Add to `claude_desktop_config.json` via `mcp-remote` for automatic Clerk PKCE OAuth sign-in. If Sign In cannot complete, create a personal access token on Account and send `Authorization: Bearer <PAT>` to the hosted URL.

```json
{
  "mcpServers": {
    "mlclustering": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ml-mcp-hgwfutt4ja-uc.a.run.app/mcp"]
    }
  }
}
```

## Google Gemini (personal access token)

Sign in on mlclustering.com, open Account, and create an MCP personal access token. Replace `<PAT>` with that token.

Gemini CLI:

```bash
gemini mcp add -t http -H "Authorization: Bearer <PAT>" mlclustering https://ml-mcp-hgwfutt4ja-uc.a.run.app/mcp
```

Gemini API / Google AI Studio (`google-genai`). Set `GEMINI_API_KEY`, `MLCLUSTERING_PAT`, and `ML_MCP_URL=https://ml-mcp-hgwfutt4ja-uc.a.run.app/mcp`:

```python
import os
from google import genai

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"],
    http_options={"api_version": "v1beta"},
)

interaction = client.interactions.create(
    model="gemini-3.8-flash",
    input="List the available mlclustering modules and check my account limits.",
    tools=[
        {
            "type": "mcp_server",
            "name": "mlclustering_mcp",
            "url": os.environ["ML_MCP_URL"],
            "headers": {
                "Authorization": f"Bearer {os.environ['MLCLUSTERING_PAT']}"
            },
        }
    ],
)

print(getattr(interaction, "output_text", None) or interaction.outputs[-1].text)
```

## Local stdio

Local stdio uses a built `mlclustering-mcp` binary and a Clerk `__session` JWT in `MLCLUSTERING_SESSION_TOKEN`. Hosted HTTP is the public integrator path. Full setup is on [https://www.mlclustering.com/docs/mcp](https://www.mlclustering.com/docs/mcp).

```json
{
  "mcpServers": {
    "mlclustering": {
      "command": "node",
      "args": ["/path/to/ML/packages/mcp-server/dist/index.js"],
      "env": {
        "MLCLUSTERING_BASE_URL": "https://www.mlclustering.com",
        "MLCLUSTERING_SESSION_TOKEN": "<Clerk __session JWT from a signed-in browser>"
      }
    }
  }
}
```

## Example CSV prompts

These prompts use public CSVs hosted on mlclustering.com. Upload once with `upload_dataset` and reuse the returned `dataset_id`.

1. **Customer segmentation**

   Segment `https://www.mlclustering.com/datasets/mall-customers.csv`. Hold out no outcome column. Run `clean_and_cluster`, interpret compact `cluster_profiles`, and share `dashboardLinks`.

2. **Telco churn benchmark**

   Audit and benchmark `https://www.mlclustering.com/datasets/telco-customer-churn.csv` for target column `Churn`. Confirm `customerID` is an ID column before training. Run `benchmark_models` with cross-validation, surface every warning, and offer `.joblib` plus `dashboardLinks`.

3. **Airline passengers forecast**

   Forecast `https://www.mlclustering.com/datasets/airline-passengers.csv` with date column `month` and value column `passengers`. Run `clean_and_forecast`, check `has_warnings` and the naive last-observation baseline, and share the time-series `dashboardLinks`.

Load [`skills/mlclustering/SKILL.md`](skills/mlclustering/SKILL.md) so the client follows the recipe vs preprocessing vs visual-pipeline decision tree, the leakage guardrails, and the artifact delivery checklist.
