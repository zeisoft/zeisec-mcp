# Zeisec Security Audit MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zeisoft-zeisec-mcp-12dbae58/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zeisoft-zeisec-mcp-12dbae58)

Free outside checks of a domain for AI assistants: can strangers send email in its name, which security settings does its website use, what software does it show, which registered names look like it, and when do the domain and its certificate run out. Answers come in plain English, with the records behind them.

The server is hosted. Connect your client to:

```
https://zeisec.com/mcp
```

It speaks Streamable HTTP and needs no API key or sign-in. All five tools are read-only. This repository holds the documentation, the directory metadata and a small stdio bridge for clients that only start local servers. The checks run at zeisec.com; their code is not in this repository.

REST API, OpenAPI file and setup for more clients: https://zeisec.com/developers/

## Tools

Each tool takes one argument, `domain`, such as `example.com`.

| Tool | What it answers |
|---|---|
| `check_email_protection` | Can strangers send fake email in the name of this domain? Reads DMARC, SPF, DKIM and MX. |
| `check_site_technology` | What is the website built with, and which exact versions does it show to everyone? |
| `check_security_settings` | Are HTTPS, HSTS, Content-Security-Policy, framing, nosniff and cookie protections on? |
| `find_lookalike_domains` | Which registered domains can people mistake for this one, and which of them receive email? |
| `check_expiry_dates` | When do the domain registration and the website certificate run out? |

The checks read public records or open the homepage once, like any visitor. They do not scan ports, guess hidden files or try passwords. They do not replace a penetration test, and a good result does not prove that a site is safe.

Every answer has a `level` (`good`, `improve`, `open` or `unknown`), a one-sentence `summary`, the `findings`, and the `page` of the same check on zeisec.com.

## Examples

Ask your assistant in plain language:

- "Can someone send fake email as example.com?"
- "Which security headers are missing on example.com?"
- "Are there registered domains that look like example.com?"
- "When does the certificate of example.com expire?"
- "Review example.com and tell me what to fix first."

## Connect a client

### Claude Code

```
claude mcp add --transport http zeisec https://zeisec.com/mcp
```

### Claude Desktop and claude.ai

Customize > Connectors > Add > Add custom connector. Name: `Zeisec`, URL: `https://zeisec.com/mcp`, no sign-in.

### Cursor

`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "zeisec": { "url": "https://zeisec.com/mcp" }
  }
}
```

### VS Code

`.mcp.json` in the main folder of the project:

```json
{
  "mcpServers": {
    "zeisec": { "type": "http", "url": "https://zeisec.com/mcp" }
  }
}
```

### Clients that only run local (stdio) servers

```
git clone https://github.com/zeisoft/zeisec-mcp
cd zeisec-mcp
pnpm install && pnpm run build
```

Then point the client at `node /path/to/zeisec-mcp/dist/index.js`. The bridge reads JSON-RPC messages from stdin, posts each one to `https://zeisec.com/mcp` and writes the answer to stdout. It needs Node 18 or later. The `Dockerfile` runs the same bridge.

## Limits

- About 60 requests a minute per IP address, shared with the REST API.
- 30 new checks of the same domain an hour, for all users together.
- 30 new checks a minute and 5,000 a day for all users of the API and the MCP server.
- The same question gets the same answer for 15 minutes. That does not count as a new check.

## Attribution

If you show an answer on a page or in an app, link to zeisec.com where people can see it. The link may be nofollow. Every answer carries one that is ready to paste, in `attribution.html`:

```html
<a href="https://zeisec.com/">Checked with Zeisec</a>
```

## Privacy

Zeisec records the domain you check, your IP address, country, network and browser or app, to run the check and to stop overuse, and keeps this for 12 months. PostHog, in the United States, receives a copy. Details: https://zeisec.com/privacy/

## Contact

hello@zeisec.com

## License

MIT, see [LICENSE](LICENSE). It covers the code and documentation in this repository.
