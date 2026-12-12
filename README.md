# CoinGecko Trending Tokens & Market Signals API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://api.coingecko.com/api/v3/search/trending` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/coingecko-trending-crypto
- **Apify Actor ID:** `furkan_orbeyi/coingecko-trending-crypto`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-coingecko-trending-crypto": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/coingecko-trending-crypto"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "item": {
    "id": "bitcoin",
    "coin_id": 1,
    "name": "Bitcoin",
    "symbol": "BTC",
    "market_cap_rank": 1,
    "thumb": "https://coin-images.coingecko.com/coins/images/1/standard/bitcoin.png?1696501400",
    "small": "https://coin-images.coingecko.com/coins/images/1/small/bitcoin.png?1696501400",
    "large": "https://coin-images.coingecko.com/coins/images/1/large/bitcoin.png?1696501400",
    "slug": "bitcoin",
    "price_btc": 0.9992691327077041,
    "score": 0,
    "data": {
      "price": 47827.59606091587,
      "price_btc": "0.9992691327077041",
      "price_change_percentage_24h": {
        "aed": 2.3274668672142913,
        "ars": 2.4638569150314003,
        "aud": 2.4536544348528495,
        "bch": 4.118412240978587,
        "bdt": 2.741263497708719,
        "bhd": 2.7394312399499876,
        "bits": -0.060010977271321216,
        "bmd": 2.341398448816353,
        "bnb": 0.9609391466256019,
        "brl": 2.2044119091549907,
        "btc": -0.06001097727132484,
        "cad": 2.456342002241809,
        "chf": 2.1599288198666025,
        "clp": 2.334430354378639,
        "cny": 2.327609317776936,
        "czk": 2.3770959244100687,
        "dkk": 2.35062667508504,
        "dot": 2.307317439020044,
        "eos": 5.981785871193382,
        "eth": 0.9410307697854481,
        "eur": 2.367556770528078,
        "gbp": 2.208419216968754,
        "gel": 2.3413984488163586,
        "hkd": 2.3319227262043944,
        "huf": 2.3623837427132437,
        "idr": 2.331591595080456,
        "ils": 2.3413984488163524,
        "inr": 2.363342826929553,
        "jpy": 2.3452034568452373,
        "krw": 2.345304036000959,
        "kwd": 2.591366454849259,
        "link": 2.5285526125306808,
        "lkr": 2.7437036552979266,
        "ltc": -0.07677208542961711,
        "mmk": 2.3413984488163484,
        "mxn": 2.280897931798582,
        "myr": 2.3413984488163435,
        "ngn": 2.387789724296715,
        "nok": 2.1797233602171753,
        "nzd": 2.4047070076563,
        "php": 2.3501838923411307,
        "pkr": 2.743633029700814,
        "pln": 2.300666517957439,
        "rub": 2.5898004085297233,
        "sar": 1.7832590708960483,
        "sats": -0.06001097727132588,
        "sek": 2.3032709379614555,
        "sgd": 2.259357461575723,
        "sol": 0.4968007501834496,
        "thb": 2.5179617532919276,
        "try": 2.226401992404176,
        "twd": 2.3321122446888127,
        "uah": 2.742690160763526,
        "usd": 2.341398448816353,
        "vef": 2.3413984488163617,
        "vnd": 2.3413984488163617,
        "xag": 2.341398448816339,
        "xau": 2.3413984488163586,
        "xdr": 2.3413984488163697,
        "xlm": 3.0603314866065547,
        "xrp": 1.2883565127052572,
        "yfi": 2.4089099846947537,
        "zar": 2.418382512595363
      },
      "market_cap": "$962,626,789,906",
      "market_cap_btc": "20111907.71713677",
      "total_volume": "$18,188,777,518",
      "total_volume_btc": "380020.5546503074",
      "sparkline": "https://data.coingecko.com/coins/1/sparkline.svg",
      "content": {
        "title": "About Bitcoin (BTC)",
        "description": "Bitcoin is the world's first decentralized cryptocurrency that enables peer-to-peer electronic cash transactions without intermediaries like banks or governments."
      }
    }
  },
  "_sourceUrl": "https://api.coingecko.com/api/v3/search/trending",
  "_extractedAt": "2026-12-12T21:22:01.017Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~coingecko-trending-crypto/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
