# Mastering AI Search by Victoria Olsina

<a href="https://trustedmcp.io/l/zcszr6senrp0yio4khed" rel="nofollow"><img src="https://trustedmcp.io/badge/s/zcszr6senrp0yio4khed.svg" alt="Featured on TrustedMCP" height="80"></a>


Assess your website’s AI search visibility using the framework developed by GEO expert Victoria Olsina.

This free, read-only MCP server lets your AI assistant search [Mastering AI Search for Crypto & Web3 Brands](https://victoriaolsina.com/mastering-ai-search-for-web3/) and cite relevant passages. Paste your homepage copy into your assistant to compare it with the book’s recommendations. The companion cannot crawl a URL, measure live rankings or change your website.

## Connect with Claude

1. Open **Your plugins**, select **Add** and choose **Add custom connector**.
2. Enter `https://book-api.victoriaolsina.com/mcp` and select **Continue**.
3. Name the connector **Mastering AI Search by Victoria Olsina**. Choose **OAuth**, then **Your own OAuth client**. Copy the public Claude client ID from the [connection guide](https://book-api.victoriaolsina.com/connect.html). Leave the client secret blank.
4. Add the connector, sign in or register with a verified email address and approve read-only access.
5. Ask “List the book sections and cite the section most relevant to technical search foundations.”

## Configure a remote MCP client

The server uses Streamable HTTP. Clients that use an mcpServers map with a URL field can start with this example.

~~~json
{
  "mcpServers": {
    "mastering-ai-search-book": {
      "url": "https://book-api.victoriaolsina.com/mcp"
    }
  }
}
~~~

Merge the entry into your existing configuration. Keep any other servers you already use. Your client must also support the service’s OAuth flow. Some clients require prior registration and cannot connect with the URL alone. Use the Claude client ID only with Claude.

## Available tools

| Tool | Purpose |
| --- | --- |
| list_book_sections | Find a section by topic. |
| search_book | Search for guidance on a specific question. |
| get_book_passage | Retrieve a passage to check the source behind an answer. |

## Try a page review

> Search the book for guidance on how AI assistants identify what a company does. Compare it with the homepage copy below. Quote the sentences that need work, suggest a rewrite and cite the book section behind each recommendation. Flag any claims that need evidence.

## About this repository

This repository contains setup instructions and example client configuration for a hosted service. The manuscript and server implementation are private. No local installation is required.

Official MCP Registry identifier: io.github.volsi-ctrl/mastering-ai-search-book

[Connection guide](https://book-api.victoriaolsina.com/connect.html) · [Victoria Olsina](https://victoriaolsina.com/) · [Privacy policy](https://victoriaolsina.com/privacy-policy/)
