Legba's Model Context Protocol integration allows any LLMs to use any of its plugins in order to perform automated tasks.

To start Legba MCP server:

```sh
sudo legba --mcp 127.0.0.1:3001
```

Once it's running, you can use it with Claude via the `supergateway` package (Claude still doesn't support SSE but only STDIO, so we'll need this for the time being). 

Edit your claude_desktop_config.json file and add:

```json
{
  "mcpServers": {
    "Legba": {
      "command": "npx",
      "args": [
        "-y",
        "supergateway",
        "--sse",
        "http://127.0.01:3001/sse"
      ]
    }
  }
}
```

You should now be able to ask the AI to perform tasks with Legba for you.

<iframe width="560" height="315" src="https://www.youtube.com/embed/PJv4Z4uSAtE?si=ZFn5WTlVgkC7C_Rm" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>