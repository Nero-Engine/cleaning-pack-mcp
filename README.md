# Cleaning Pack

[![Cleaning Pack MCP connector](https://glama.ai/mcp/connectors/io.github.Nero-Engine/cleaning-pack/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Nero-Engine/cleaning-pack)

Free tools a UK cleaning business's AI assistant uses on the job: hours and prices for regular, deep, end of tenancy and after builders cleans, carpet and upholstery cleaning, pressure washing with water, sand and sealer, window and gutter cleaning with work at height checks, chemical never mix checks and COSHH, and waste carrier and dirty water rules.

**Endpoint:** `https://cleaning-pack.nerolabs.workers.dev/mcp` (MCP, Streamable HTTP)
**Sign-in:** None. No account, no key and no sign-in: add the address and use it.
**How to connect:** https://cleaning-pack.nerolabs.workers.dev/docs
**Privacy:** https://cleaning-pack.nerolabs.workers.dev/privacy
**Support:** founder@neroengine.com

## Tools

| Tool | What it does |
|---|---|
| `list_capabilities` | What Cleaning Pack can do. Lists Cleaning Pack's tools, room times, surfaces, chemicals covered, default rates and what it deliberately does not do. |
| `quote_clean` | House or flat clean: hours and price. Prices a domestic clean from a property ("3 bed semi", "2 bed flat", "studio") or a rooms list. |
| `quote_carpet_clean` | Carpet and upholstery cleaning quote. Prices carpet, stairs, rug and upholstery cleaning. |
| `quote_pressure_wash` | Pressure washing quote: time, water, sand, sealer. Prices pressure washing and soft washing. |
| `quote_windows_and_gutters` | Window and gutter cleaning quote with work at height checks. Prices window cleaning, gutter clearing or both. |
| `chemical_safety_check` | Cleaning chemicals: never mix and COSHH check. Checks a list of cleaning products (names or ingredients, for example "thick bleach", "limescale remover", "oven cleaner", "patio biocide") for what each one is, its hazards, PPE and surfaces never to use it on, and every dangerous pair (bleach with acid gi... |
| `waste_and_water_rules` | Waste carrier, dirty water and hosepipe ban rules. Says whether a UK cleaning business needs a waste carrier registration and which tier (upper tier to take any customer's waste away, lower tier for only its own), with the regulator's registration and search links for England, Wales, Scotland or Northern Ir... |
| `waste_carrier_check` | Live check of the Environment Agency waste carrier register. Searches the Environment Agency public register of waste carriers, brokers and dealers (England) live, by registration number (for example CBDU123456) or business name with an optional postcode. |
| `food_business_check` | Live food hygiene rating of a food business client. Looks up a cafe, restaurant, pub, takeaway or other food business live on the Food Standards Agency ratings service by name and postcode: its current rating (0 to 5), date of inspection, hygiene, structural and management scores (lower is better) and counci... |
| `trade_profile` | Check the cleaning business's details. Checks the cleaning business's own details (Nero Trade Profile v1: trading name, Companies House number, trade body or scheme and number such as BICS, FWC or NCCA, postcode, contact, Nero Work services) and returns them cleaned, with a stable `nero_trade_re... |

Every tool carries a plain title and the read-only, destructive and open-world hints, so your AI app can ask before anything that changes data.

## Skills

The server also serves ready playbooks over the MCP Skills extension (`skills/list`, `resources/read`), so an AI app that supports skills can follow them:

- **quote-a-cleaning-job**: Turn a customer's cleaning enquiry into a priced quote for a UK cleaning business: a regular, deep, end of tenancy, move in or after builders clean, with ovens and extras, plus carpets and upholstery if asked, and the checks to pass on. Use when a cleaner says "quote this clean", pastes an enquiry, or gives a property and a type of clean.
- **outdoor-cleaning-job**: Plan and price an outdoor cleaning job for a UK pressure washing, window or gutter cleaning business: driveway, patio, decking or render washing with sand and sealer, windows and gutters, with the water, dirty water, hosepipe ban, chemical and work at height rules for the day. Use when a business says "quote this driveway", "how much for gutters", or is planning an outdoor job.

## Connect

- **Claude (web or desktop):** Settings, Connectors, Add custom connector, paste the endpoint.
- **ChatGPT:** Settings, Apps and connectors, Advanced settings, switch on Developer mode, then Create, paste the endpoint, No authentication.
- **Claude Code:** `claude mcp add --transport http cleaning-pack https://cleaning-pack.nerolabs.workers.dev/mcp`
- **Cline:** add `"cleaning-pack": { "type": "streamableHttp", "url": "https://cleaning-pack.nerolabs.workers.dev/mcp" }` under `mcpServers` in cline_mcp_settings.json (see llms-install.md).
- **Gemini CLI:** `gemini extensions install https://github.com/Nero-Engine/cleaning-pack-mcp`
- **Cursor, VS Code, Windsurf and others:**

```json
{ "mcpServers": { "cleaning-pack": { "type": "http", "url": "https://cleaning-pack.nerolabs.workers.dev/mcp" } } }
```

## Try asking

- "Price an end of tenancy clean on a 2 bed flat with an oven and fridge, at 20 pounds an hour."
- "Quote a 40 square metre block paving driveway: wash, re sand and seal. How much water will I use?"
- "Can I use thick bleach and limescale remover on the same bathroom, and do I need a waste carrier licence to take gutter sludge away?"

## Good to know

- Built for UK cleaning businesses. Every answer shows its working and sources and lists what the trade must check. The trade doing the work stays responsible for it.
- Free forever: no sign-up, no key, no daily cap, no paid plan.
- Times, quantities and prices are indicative estimates, not a site survey. Every default rate is labelled in the answer; pass your own.
- UK rules (COSHH, Work at Height Regulations 2005, waste carrier registration, dirty water and hosepipe bans) are summarised in our own words from GOV.UK and HSE guidance, with the source named in every answer.

## Privacy

What is kept, what is never kept, and how to get data deleted: https://cleaning-pack.nerolabs.workers.dev/privacy. Usage counts log the tool name, time, AI app name, country and a one-way scrambled caller code; never your questions, the answers or IP addresses.

This repository holds the listing only (README and server.json). The server runs at the endpoint above.

Built by Nero Labs (Nero Engine Group Ltd, UK).
