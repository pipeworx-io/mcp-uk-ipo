# @pipeworx/uk-ipo

UK trade marks (by number, and by owner) and UK patents (by number, with legal-status history) from the UK Intellectual Property Office's public registers. Live per call; nothing is stored.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 6326+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `uk_tm_get(number)` — one UK trade mark: status, the mark (text for word marks, image link for figurative marks), filing / registration / renewal dates, every class with its goods and services terms, owners (with country of incorporation and an `owner_id`), the IPO representative, and first publication journal and date.
- `uk_tm_owner_marks(owner_id, page?)` — the marks held by one owner (the `owner_id` comes from a `uk_tm_get` record): number, status, mark type, mark text, file date and classes, 20 per page.
- `uk_patent_get(number, include_history?, max_events?, include_classification?)` — one UK patent by publication number (GB2500000) or application number (GB1203846.9): title, owner, filing date, in-force status and reason, abstract, legal-status history (renewals, lapse; WIPO ST.27 codes) and last renewal; IPC and CPC codes on request.

## What is NOT searchable

Say this to callers plainly; the tool descriptions do.

- **Trade mark text search** (by mark name, owner name or class) is not available. The IPO's text search sits behind a bot challenge, which this pack does not work around. Look up by number, or list an owner's marks by `owner_id`.
- **Registered designs** are not covered. The IPO's design register is a token-and-cookie form with no number-addressed page, so it is not read.
- **Patent search** by text, owner or date is not offered; the register is read by number only.
- EU and WIPO (Madrid) registrations are not served; UK national marks only, including the UK00009... marks created from EU marks in 2021.
- Trade mark prosecution history, oppositions and patent documents are not read.

## Auth

Keyless.

## Data sources

- UK Intellectual Property Office, trade marks register.
- UK Intellectual Property Office, patents register ("Search for intellectual property").

Neither register has an API; their public record pages are read.

## Terms

Every page of both registers carries this notice, quoted from the pages as served:

> All content is available under the Open Government Licence v3.0, except where otherwise stated
> © Crown copyright

Open Government Licence v3.0 permits copying, publishing, distributing, transmitting, adapting and commercial exploitation of the information, on condition that the source is acknowledged. Attribution used here: "Contains public sector information licensed under the Open Government Licence v3.0, UK Intellectual Property Office." Every response also carries a `source` field naming the publisher and licence.

## Personal data

The registers print owners' names and addresses. Names are served. An address is served only for a party whose name carries a legal-entity or firm designator (Ltd, Limited, PLC, LLP, GmbH, N.V., University, Solicitors, ...); any other party may be an individual, so it keeps its name and country and loses its street address, announced as `address_withheld`. In patent history, entries recording a change of a party's address or representative are reduced to their category. This is the same default ip-australia applies under Bruce's `no-individual-addresses` ruling (fleet #3675); no ruling covers this pack yet, so the default is to withhold.

## Notes for the next person

- A number the register does not hold does not answer 404: it redirects to the search page with HTTP 200. The parser treats a missing record heading as "not found".
- The register answers a "Service Captcha" to some desktop networks and not to the gateway's network. Smoke tests run from a laptop can fail for that reason alone; the post-deploy probe is the real check.
- Abstracts on the patent page are collapsed with a screen-reader "..." marker; the full text is in the page and is rejoined.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "uk-ipo": {
      "url": "https://gateway.pipeworx.io/uk-ipo/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/uk-ipo/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/uk-ipo/mcp?meta=1` lists this pack's tools plus **up to 49 shared Pipeworx tools** (49 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/uk-ipo/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 6326+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/uk_tm_get \
  -H 'Content-Type: application/json' \
  -d '{"number":"UK00003520000"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/uk_tm_get`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-uk-ipo` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/uk-ipo/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "uk-ipo": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-uk-ipo"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Uk Ipo data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
