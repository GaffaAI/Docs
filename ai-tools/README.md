---
description: Use Gaffa with your favourite AI coding tools.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Gaffa AI Tools

AI assistants write much better code when they have accurate, up-to-date context about the API they're using. Gaffa gives your AI tools that context, so you can ask for working Gaffa code without pasting documentation into every chat.

### What's available

There are four ways to connect Gaffa to your AI tools:

* [**AI skills**](tools/gaffa-ai-skills.md) - teach your coding agent to write and review Gaffa code, find information on a live website, debug a failing request, and prepare a support report. They work in Claude Code, Codex, Cursor, GitHub Copilot, Antigravity, and Pi. Install them with one command using the [Gaffa CLI](tools/gaffa-cli.md), which also sets up the docs MCP server for you.
* [**Docs MCP server**](tools/gaffa-docs-mcp-server.md) - gives any tool that supports MCP live access to the Gaffa docs. Your assistant searches and reads only the pages it needs, and always gets the latest version. It needs no API key, and it can't access your account or spend credits.
* [**Gaffa MCP server**](tools/gaffa-mcp-server.md) - lets your assistant run browser requests and read the results for you. You sign in with your Gaffa account instead of using an API key, and browser requests use your credits. It works with Claude Code and Codex, and includes the docs tools too.
* [**llms.txt**](https://gaffa.dev/docs/llms-full.txt) - a single file with a concise overview of the Gaffa API that you can paste into any AI assistant, such as ChatGPT or Claude. It's a snapshot of the docs, so use it when your tool doesn't support MCP.&#x20;

To set up the skills and the docs MCP server in one step, run `npx @gaffa-dev/cli install`. See the [Gaffa CLI](tools/gaffa-cli.md) reference for every command and option.

### Where to start

* **To set up the AI skills in one command,** use the [Gaffa CLI](tools/gaffa-cli.md). It installs the skills in your coding tools and connects the docs MCP server for you.
* **If you only want your AI agent to read the Gaffa docs,** connect the [docs MCP server](tools/gaffa-docs-mcp-server.md). It can look things up, but it can't run requests.
* **If you want your AI agent to run Gaffa requests, debug them, and help you report issues,** connect the [Gaffa MCP server](tools/gaffa-mcp-server.md) or install the [AI skills](tools/gaffa-ai-skills.md). With the Gaffa MCP server, you sign in to your Gaffa account, so you don't need an API key. The AI skills also help you write and debug your code, but you need to set an API key.
* **If you're using an AI tool without skills or MCP,** use [llms.txt](https://gaffa.dev/docs/llms-full.txt). Paste it into your chat to give the AI context about Gaffa.
