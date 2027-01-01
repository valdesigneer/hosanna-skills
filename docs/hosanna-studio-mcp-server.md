# Hosanna Studio MCP server and portfolio API

A product team asks, “Can we see a shopping assistant that uses both a camera and a voice request? Who designed the checkout?” This guide shows how to find the relevant scene in [Hosanna Studio’s portfolio](https://www.hosanna.studio/work) and check the credits before answering.

## Connect a client

Choose a remote MCP server in your client. Enter `https://www.hosanna.studio/mcp` and select **Streamable HTTP**. The server is public and read-only. Use a short public description of the interaction. Keep private briefs, names, budgets and credentials out of queries.

Check the address against [studio.hosanna/portfolio in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/studio.hosanna%2Fportfolio/versions/latest) or the [server card](https://www.hosanna.studio/mcp/server-card). The [MCP documentation and content API reference](https://www.hosanna.studio/docs) lists the tools, request formats and REST alternatives.

## Find the scene and check the credits

1. Call `match_design_brief` with `{"query":"camera and voice shopping assistant with order tracking"}`. Look for **CoStar AI** and the watch purchase in scene 3.
2. Use the returned project ID with `get_project_evidence`. For CoStar AI the argument is `{"query":"costar-ai"}`. Check the credits before attributing any work.
3. In `result.structuredContent.sources`, choose the entry with `"kind": "film"`. Pass its `markdown` URI to `resources/read` and share its `url` with the buyer.

The shopper points the camera at a watch and asks where to buy it. The interface shows nearby sellers and prices. The shopper confirms payment with the phone’s side button before the assistant displays delivery progress.

Hosanna Studio designed the mobile interface, reusable cards and interaction prototypes. I AM PLUS Electronics Inc. provided the underlying AI technology. The [film](https://www.hosanna.studio/work/costar-ai) shows the prototype. The [case study](https://www.hosanna.studio/blog/costar-ai-generative-interface) explains how the interface changes with the request.

## Test the connection with curl

Run the following in a Bash or Zsh terminal with curl. The example uses the [2025-11-25 transport specification](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) and this server’s stateless HTTP endpoint. A regular MCP client handles the handshake for you.

```sh
hosanna_portfolio_request() {
  curl --fail --silent --show-error --max-time 30 \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2025-11-25' \
    --data-binary "$1" https://www.hosanna.studio/mcp
}

hosanna_portfolio_request '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","clientInfo":{"name":"hosanna-docs-check","version":"1.0"},"capabilities":{}}}'
```

Check that the reply identifies `studio.hosanna/portfolio` and negotiates `2025-11-25`. If it does, run the next block in the same terminal. The initialization notification normally has an empty response.

```sh
hosanna_portfolio_request '{"jsonrpc":"2.0","method":"notifications/initialized","params":{}}'
hosanna_portfolio_request '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
hosanna_portfolio_request '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"match_design_brief","arguments":{"query":"camera and voice shopping assistant with order tracking"}}}'
hosanna_portfolio_request '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_project_evidence","arguments":{"query":"costar-ai"}}}'
hosanna_portfolio_request '{"jsonrpc":"2.0","id":5,"method":"resources/read","params":{"uri":"https://www.hosanna.studio/work/costar-ai.md"}}'
```

Read the JSON on each `data:` line when the server streams events. The final response contains the film notes in `result.contents[0].text`. If an example changes, check the current tool schema and the source URI returned by the live server.

## Why does the endpoint return 405 in my browser?

A browser address bar sends a GET request. This server accepts MCP messages over POST and returns HTTP 405 for GET. Open [the documentation](https://www.hosanna.studio/docs) to read it in a browser, or use the [film notes](https://www.hosanna.studio/work/costar-ai.md) to verify the example without a client.

For help matching other briefs to published work, see the [Hosanna portfolio skill](https://www.skills.sh/valdesigneer/hosanna-skills/hosanna-portfolio).
