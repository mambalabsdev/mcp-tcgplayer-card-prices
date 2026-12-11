# TCGplayer Card Prices MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-tcgplayer-card-prices/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-tcgplayer-card-prices) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-tcgplayer-card-prices%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-tcgplayer-card-prices&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-tcgplayer-card-prices)](https://www.npmjs.com/package/@mambalabsdev/mcp-tcgplayer-card-prices) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-tcgplayer-card-prices)](https://www.npmjs.com/package/@mambalabsdev/mcp-tcgplayer-card-prices) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-tcgplayer-card-prices)](https://github.com/mambalabsdev/mcp-tcgplayer-card-prices/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-tcgplayer-card-prices) <a href="https://serverdex.io/server/com-mambabuilt-mcp-tcgplayer-card-prices?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Tcgplayer Card Prices: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs TCGplayer Card Prices actor on Apify. TCGplayer card prices as rows.

![TCGplayer Card Prices output sample](docs/screenshots/tcgplayer-card-prices.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes card names, a set, a product line, or TCGplayer product IDs, and returns one row per product with market price, lowest listing, the spread between them (`price_spread_usd`, `price_spread_pct`), listing count, set, card number, and rarity. Price points add market and median prices per printing.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-tcgplayer-card-prices": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-tcgplayer-card-prices"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `get_tcgplayer_card_prices` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "What is the TCGplayer market price of Charizard cards from Pokemon?"
- "List the most expensive cards in the Magic Foundations set on TCGplayer."

## Tool

`get_tcgplayer_card_prices`. One tool. Example arguments:

```json
{
  "search_terms": [
    "charizard"
  ],
  "product_line": "pokemon",
  "max_results_per_search": 20
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `search_terms` | array | no | Card or product names to search on TCGplayer, for example charizard, black lotus, or blue-eyes white dragon. Each term is one search. Wrap a Clay column in a one item list. |
| `product_ids` | array | no | Optional. TCGplayer product numbers or product URLs, for example 219059 or https://www.tcgplayer.com/product/219059. Returns each product's current prices. |
| `product_line` | string | no | Optional. Limits every search to one game, for example pokemon, magic, yugioh, lorcana-tcg, one-piece-card-game, flesh-and-blood-tcg, or digimon-card-game. Alone, with no search term, it lists the whole line. |
| `set_name` | string | no | Optional. Limits every search to one set, as TCGplayer names it, for example Foundations or Battle Academy. Alone, with no search term, it lists the whole set. |
| `sort` | string | no | relevance (default), price_high, price_low, or name. Sorting is by market price. |
| `max_results_per_search` | number | no | Products to return for each search term, set, or product line. Default 100, maximum 9999. |
| `include_price_points` | boolean | no | yes reads each product's market price, listed median, and buylist market price for each printing, such as Normal and Foil, charged as a product row with price points instead of a product row. Default no. |
| `dedupe` | boolean | no | yes (default) returns each product once per run, so a product found by two searches is charged once. no returns it again for each search, charged each time. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount, counting the run start. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `product-row`, one product with its market price | $0.005 | $0.00475 | $0.0045 | $0.00425 |
| `product-detail-row`, one product with price points per printing | $0.008 | $0.0076 | $0.0072 | $0.0068 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Repeats, empty searches, summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/tcgplayer-card-prices](https://apify.com/mambalabs/tcgplayer-card-prices)

## License

MIT. See [LICENSE](LICENSE).
