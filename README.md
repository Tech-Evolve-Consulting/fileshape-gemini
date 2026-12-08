# Fileshape for Gemini CLI

Ask Gemini CLI about your Excel, CSV and PDF files.

[Fileshape](https://fileshape.app) cleans each file once (real header row, numbers, ISO dates) and gives your AI read-only tools to query it: exact totals and counts over every row, with row numbers to check them. Group files into collections, choose which files each app can see, and mask or hide personal columns before anything is shared.

## Install

```sh
gemini extensions install https://github.com/Tech-Evolve-Consulting/fileshape-gemini
```

Then start `gemini`. The first time a Fileshape tool runs, Gemini CLI opens a browser to sign in to Fileshape and approve access (OAuth). Add files at https://fileshape.app/account/datasets.

Try:
- "What files do I have in Fileshape?"
- "Total spend by month in my bank statement"
- "Top 10 customers by order value"

## What it is

This extension only points Gemini CLI at the hosted MCP server `https://mcp.fileshape.app/mcp` (Streamable HTTP, OAuth). Every tool is read-only. No code runs on your machine.

- Privacy: https://fileshape.app/privacy
- Support: support@fileshape.app
