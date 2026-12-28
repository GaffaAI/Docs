---
description: >-
  Connect your AI assistant or coding agent to the Gaffa MCP server so it can
  run browser requests from your Gaffa account, without an API key.
---

# Gaffa MCP Server

The Gaffa [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server lets your AI assistant use Gaffa directly. Once it's connected, you can ask for a screenshot, a page as markdown, or data from a table, and your assistant sends the request, waits for it to finish, and reads the result.

The server URL is:

```
https://mcp.gaffa.dev/mcp
```

You sign in with your Gaffa account, so you don't need an API key.

{% hint style="warning" %}
Browser requests sent through this server use your Gaffa credits, just like requests sent through the API. See [Credits and pricing](https://app.gitbook.com/s/yUba6osOT5MkKiV0wmgr/credits-and-pricing).
{% endhint %}

## Gaffa MCP server or docs MCP server?

Gaffa has two MCP servers:

|                           | Gaffa MCP server            | [Gaffa Docs MCP server](gaffa-docs-mcp-server.md) |
| ------------------------- | --------------------------- | ------------------------------------------------- |
| **URL**                   | `https://mcp.gaffa.dev/mcp` | `https://gaffa.dev/docs/~gitbook/mcp`             |
| **Sign-in**               | Your Gaffa account          | None                                              |
| **Searches the docs**     | Yes                         | Yes                                               |
| **Runs browser requests** | Yes                         | No                                                |
| **Uses credits**          | Yes, for browser requests   | No                                                |

Use the Gaffa MCP server if you want your assistant to run requests for you. Use the docs server if you only want help writing code. The Gaffa MCP server includes the docs tools, so you don't need both.

## Connect the server

{% tabs %}
{% tab title="Claude Code" %}
{% stepper %}
{% step %}
### Add the server

Run this in your terminal, from your project folder:

```bash
claude mcp add --transport http gaffa https://mcp.gaffa.dev/mcp
```

This adds the server for you, in the current project only. Add `--scope user` to use it in all your projects, or `--scope project` to save it in a `.mcp.json` file you can share with your team. Each person signs in with their own Gaffa account.
{% endstep %}

{% step %}
### Sign in

Run this in the same folder:

```bash
claude mcp login gaffa
```

Your browser opens. Sign in to Gaffa and approve access. You can also sign in from inside Claude Code: run `/mcp`, then select `gaffa`.
{% endstep %}

{% step %}
### Check the connection

```bash
claude mcp get gaffa
```

The status should be **Connected**. If Claude Code was already open, start a new session so it loads the tools.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Codex" %}
{% stepper %}
{% step %}
### Add the server and sign in

Run this in your terminal:

```bash
codex mcp add gaffa --url https://mcp.gaffa.dev/mcp
```

This adds the server for all your projects and starts the sign-in. If your browser doesn't open, use the link Codex prints. Sign in to Gaffa and approve access.
{% endstep %}

{% step %}
### Check the connection

```bash
codex mcp list
```

`gaffa` should be listed as **enabled**, with **OAuth** under Auth. If Codex was already open, restart it so it loads the tools.
{% endstep %}
{% endstepper %}

To sign in again later, run `codex mcp login gaffa`.
{% endtab %}

{% tab title="Other tools" %}
Add a new remote server in your tool's MCP settings and use:

* **URL:** `https://mcp.gaffa.dev/mcp`
* **Transport:** HTTP (sometimes called "Streamable HTTP")
* **Authentication:** OAuth. Your tool should open a browser window where you sign in to Gaffa.

Your tool needs to support OAuth with Client ID Metadata Documents (CIMD). Tools that only support dynamic client registration can't sign in yet.
{% endtab %}
{% endtabs %}

## Try it

Ask for what you want in plain language, and mention Gaffa so your assistant knows to use it:

> _"Use Gaffa to take a full-page screenshot of https://books.toscrape.com and tell me what's on the page."_

> _"Use Gaffa to get https://books.toscrape.com as markdown, then list the first five book titles and prices."_

> _"Show me my most recent Gaffa requests and how many credits each one used."_

For the second prompt, the assistant sends a browser request with a `generate_markdown` action, reads the output file, and answers with something like this:

| Title                                 | Price  |
| ------------------------------------- | ------ |
| A Light in the Attic                  | £51.77 |
| Tipping the Velvet                    | £53.74 |
| Soumission                            | £50.10 |
| Sharp Objects                         | £47.82 |
| Sapiens: A Brief History of Humankind | £54.23 |

When we ran it, the request took about three seconds and used 1 credit.

## Available tools

Your assistant decides when to use these, so you don't need to call them yourself.

**Use the Gaffa API**

<table><thead><tr><th width="241.10577392578125">Tool</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_endpoints</code></td><td>Lists the Gaffa API endpoints.</td></tr><tr><td><code>get_endpoint</code></td><td>Returns the parameters, request body, and responses for one endpoint.</td></tr><tr><td><code>call_endpoint_read</code></td><td>Calls a <code>GET</code> endpoint, for example to check a request's status or list your recent requests.</td></tr><tr><td><code>call_endpoint_write</code></td><td>Calls a <code>POST</code>, <code>PUT</code>, or <code>DELETE</code> endpoint. This is the tool that sends browser requests, so it can use credits. It can also create, update, and delete data schemas.</td></tr><tr><td><code>read_output</code></td><td>Reads the output file from a browser request, such as markdown, HTML, or a screenshot.</td></tr></tbody></table>

**Search the docs**

<table><thead><tr><th width="223.8260498046875">Tool</th><th>What it does</th></tr></thead><tbody><tr><td><code>searchDocumentation</code></td><td>Searches the Gaffa docs and returns matching sections.</td></tr><tr><td><code>getPage</code></td><td>Fetches the full content of a docs page.</td></tr><tr><td><code>askQuestion</code></td><td>Answers a question about Gaffa, with links to the source pages.</td></tr><tr><td><code>sendFeedback</code></td><td>Reports a problem in the docs to the Gaffa team.</td></tr></tbody></table>

{% hint style="info" %}
If your tool asks before it runs each MCP tool, keep that on for `call_endpoint_write`. You can then check each request before it uses credits or changes anything in your account.
{% endhint %}

## Limits

* **Plan limits apply.** Requests count towards your [plan's concurrent request limit](https://app.gitbook.com/s/yUba6osOT5MkKiV0wmgr/features/browser-requests/concurrency-and-queueing#limits-by-plan), including any you send from your own code.
* **Text outputs** are cut off after 100,000 bytes.
* **Screenshots** can be read up to 2 MB.
* **PDFs, videos, and other files** can't be read by `read_output`. Open the output URL yourself instead.

## Troubleshooting

* **The server shows "Needs authentication".** You haven't signed in yet, or your sign-in has ended. In Claude Code, run `claude mcp login gaffa`. In Codex, run `codex mcp login gaffa`.
* **"Does not support dynamic client registration".** Your tool doesn't support the sign-in method this server uses. Use Claude Code or Codex instead.
* **`claude mcp login` says "stdin isn't a terminal".** Run it in a normal terminal window, not from a script or a background process.
* **Claude Code can't find `gaffa` in another project.** By default the server is only added to the project where you ran the command. Add it again with `--scope user`.
* **The tools don't appear after you sign in.** Start a new session in your AI tool.
* **`concurrency_limit_exceeded`.** You've reached the number of requests your plan can run at once. Wait for the running request to finish, then try again.
* **The assistant writes code instead of running the request.** Ask it to "use the Gaffa MCP server".
* **The server doesn't connect.** If you're behind a proxy, firewall, or sandbox, allow `gaffa.dev` and `*.gaffa.dev`.

Still stuck? [Contact Gaffa](https://gaffa.dev/contact).
