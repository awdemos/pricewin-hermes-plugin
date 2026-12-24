# PriceWin plugin for Hermes

Inline result cards for hotel, flight and generic product searches in the Hermes Desktop transcript. Travel search comes from the bundled PriceWin MCP (Model Context Protocol) server; the desktop half turns the agent's plain-text result markers into cards instead of raw text.

This repository is a fork of an upstream Agent Plugins v1 package.

## What it does

The package bundles three pieces:

- **`mcp.json`**: the PriceWin MCP server at `https://mcp.price.win/mcp`, using Streamable HTTP transport, with no account or API key. See the file itself for what the server declares.
- **`skills/pricewin-price-watch`**: instructions for the agent on how to search each market, what to ask the user when details are missing, how to watch a price over time, and how to read prices in USD.
- **`desktop/plugin.js`**: a single-file Hermes Desktop plugin that renders hotel, flight and product cards in the transcript.

Travel results are live across Booking.com, Agoda, Trip.com and Traveloka. For other markets (products, listings, deals) the agent does ordinary web research and the same product card is used for the result.

## Install

Prerequisites: Hermes Desktop with the `hermes` CLI already installed on the machine. The plugin itself is JavaScript and is loaded uncompiled by the desktop app.

```bash
hermes plugins install pricewin
hermes plugins enable pricewin
```

Start a new session so the MCP tools load. The tools appear as `mcp_pricewin_<tool>`.

The desktop half is **off by default** after install: turn it on under Capabilities → Plugins → PriceWin → Desktop.

## What it renders

The agent writes a directive on its own paragraph. A directive is a plain-text marker that the desktop app replaces with a card:

```
::pricewin-hotel{name="Liberty Central Riverside" price="58" stars="4"
                 area="District 1, Ho Chi Minh City" ota="agoda"
                 link="agoda.com/liberty-central/hotel/ho-chi-minh-city-vn.html?..."}

::pricewin-flight{route="SGN → HAN" airline="Vietnam Airlines" price="72"
                  depart="06:15" duration="2h10m" stops="0"
                  link="trip.com/flights/..."}

::pricewin-product{name="Sony WH-1000XM5" price="279" condition="new"
                   link="amazon.com/dp/B09XS7JWHH"}
```

![Hotel card](docs/hotel-cards.png)

`pricewin-product` is the generic card for any market: title, price, optional seller, condition and note, and a link.

**`link` has no `https://` and no `www.`.** Hermes Desktop turns any URL in a message into a hyperlink before it looks for directives, and a directive with a hyperlink inside is no longer one, so it shows as raw text. The PriceWin MCP server returns every result with a `link` already in this form. A directive that uses `url="https://…"` instead is still read when it survives link parsing.

| Directive | Attributes |
|---|---|
| `pricewin-hotel` | `name` (required), `price` (USD), `stars` (1–5), `area`, `ota` (online travel agency), `note`, `link` |
| `pricewin-flight` | `route` (required), `price` (USD), `airline`, `depart`, `duration`, `stops`, `link` |
| `pricewin-product` | `name` (required), `price` (USD), `seller`, `condition`, `note`, `link` |

The `pricewin-price-watch` skill is what teaches the agent to emit these.

## Safety

Directive attributes are untrusted model output, so `desktop/plugin.js` validates all of them and drops anything it cannot parse. Read that file for the exact rules; in summary:

- The link (`link`, or the older `url`) must resolve to `https:` and be on a fixed list of known marketplaces and online travel agencies that the results point to, subdomains included. Any other host renders no link at all, so a hallucinated URL never becomes a click target. The button label is taken from the URL, never from the model's text.
- `price` must be a positive number; `stars` must be 1–5.
- A card with no `name` (hotel, product) or `route` (flight) renders nothing.

The desktop half makes no network requests, reads no files, and stores no state. Links open in the system browser. A card never takes a booking or a payment: an OTA result is booked on the linked site, and no step in this plugin takes money.

The MCP server also exposes booking-related tools, including request, status check and cancellation flows. Cancellation is gated behind a single-use token sent to the guest's email, so nothing is cancelled without access to that inbox. Check `mcp.json` and the PriceWin documentation for the current tool list and behaviour.

## Development

`desktop/plugin.js` is loaded uncompiled: there is no build step, and JSX syntax will not parse. UI is written with `jsx()` / `jsxs()` calls, and `@hermes/plugin-sdk`, `react` and `react/jsx-runtime` are the only importable specifiers, which is why the plugin is a single file.

To develop against a live app, symlink the package into the Hermes home directory and reload desktop plugins:

```bash
ln -s "$PWD" ~/.hermes/plugins/pricewin
hermes plugins doctor pricewin
hermes plugins validate pricewin
```

The reload command is reached from the command palette in Hermes Desktop (⌘K → **Reload desktop plugins** on macOS); the palette shortcut may differ on other platforms.

## Repository layout

- `plugin.json`: plugin manifest
- `mcp.json`: MCP server configuration
- `desktop/plugin.js`: desktop card renderer
- `skills/pricewin-price-watch/SKILL.md`: search and price-watch instructions
- `docs/`: images used by this README

## License

MIT
