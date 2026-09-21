# Nursing Home Database — MCP

Public documentation for the **Nursing Home Database** [Model Context Protocol](https://modelcontextprotocol.io/) server. It exposes US skilled nursing facility search, detail, ownership, and owner portfolio data — including CMS nurse hours, turnover, and inspection scores — to AI assistants and other MCP clients.

**Website:** [nursinghomedatabase.com](https://www.nursinghomedatabase.com)  
**Contact:** [Contact page](https://www.nursinghomedatabase.com/contact)

## MCP endpoint

| | |
|---|---|
| **Transport** | Streamable HTTP (JSON-RPC 2.0 over HTTPS) |
| **URL** | `https://mcp.nursinghomedatabase.com/mcp` |
| **Auth** | None required for discovery and tools (public access) |
| **Version** | `1.3.0` |

Send a standard MCP session: `initialize` → `notifications/initialized` (optional; may receive HTTP 204) → `tools/list` → `tools/call` as needed.

## REST API (no MCP required)

Same payload as the tools, over plain HTTPS. Families and GPT Actions should start here.

| | |
|---|---|
| **Base** | `https://www.nursinghomedatabase.com/api/v1/nh` |
| **OpenAPI 3** | `https://www.nursinghomedatabase.com/api/v1/nh/openapi.json` |
| **Auth** | None |

Example: `GET /facilities?address=500+E+Cesar+Chavez+St,+Austin,+TX+78701&radius_miles=15`  
Compare: `GET /facilities/compare?ids=676266,455862`

## Tools

After `tools/list`, you will see tools such as:

| Tool | Purpose |
|------|---------|
| `search_facilities` | Finds certified SNFs near an address (or by name/city/state/ownership type) so you can shortlist more than three homes using hours, turnover, and inspection scores |
| `search_facilities_by_ownership` | Same search, with CMS `ownership` type required. Call `list_distinct_values` with `field=ownership` first |
| `get_facility` | Opens one home by CMS provider number or site slug, with the same hours, turnover, inspection, beds, and penalty fields as search |
| `compare_facilities` | Same schema for up to 25 CCNs/slugs — prefer this over looping `get_facility` (MCP is 60 req/min) |
| `get_facility_ownership` | Lists who owns a home and in what role |
| `search_owners` | Finds nursing-home owners by name |
| `get_owner` | Opens an owner’s portfolio of certified SNFs |
| `list_file_dates` | Lists CMS monthly snapshot dates in the database so you can look at a prior month |
| `list_distinct_values` | Distinct CMS values and counts for a ProviderInfo field (`ownership`, `state`, `sffstatus`, `chainname`, …) |
| `get_data_freshness` | Reports when the latest CMS file was published and how many rows it contains |

Exact parameters and schemas are returned in the `tools/list` response (`inputSchema` per tool).

### Historical months (`filedate`)

By default every lookup uses the **latest** CMS monthly file. To retrieve a prior month:

1. Call `list_file_dates` (returns `current`, `filedates` newest first, and `known_gaps` for unpublished months).
2. Pass one of those dates as `filedate` (`YYYY-MM-DD` or `YYYY-MM`) on `search_facilities`, `search_facilities_by_ownership`, `get_facility`, `get_facility_ownership`, `search_owners`, `get_owner`, or `list_distinct_values`.

CMS snapshots are stored as the first of the month (`YYYY-MM-01`). A value like `2026-07` or `2026-07-15` is normalized to `2026-07-01`. Unknown dates return a validation error — call `list_file_dates` rather than guessing.

### `search_facilities`

Finds certified SNFs near an address so you can shortlist more than three homes using hours, turnover, and inspection scores. You can also search by name, city, state, or ZIP.

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Free-text facility name |
| `address` | string | Origin address for distance search (e.g. `150 Corporate Woods Drive, Magnolia, TX 77354`) |
| `city` | string | City filter |
| `state` | string | State filter |
| `zip` | string | ZIP code filter |
| `radius_miles` | number | Straight-line radius in miles; defaults to `25` when `address` is provided |
| `min_overall_rating` | integer | Minimum CMS overall star rating (already on REST; also on this MCP tool) |
| `max_overall_rating` | integer | Maximum CMS overall star rating (already on REST; also on this MCP tool) |
| `abuse_icon` | string | Filter by CMS abuse icon (`Y` / `N`, `true` / `false`) (already on REST; also on this MCP tool) |
| `sffstatus` | string | When set, keep homes that have a CMS Special Focus Facility (or candidate) status (already on REST; also on this MCP tool) |
| `ownership` | string | CMS ownership type. Prefixes `For profit`, `Non profit`, and `Government` match that kind. Call `list_distinct_values` with `field=ownership` for exact values |
| `sort` | string | Sort key (see [Sort keys](#sort-keys) below) |
| `limit` | integer | Max results |
| `offset` | integer | Pagination offset |
| `filedate` | string | Optional CMS monthly snapshot from `list_file_dates` (defaults to the latest month) |

If the supplied address cannot be resolved to a valid location, the API returns an address-specific validation error rather than a generic internal failure.

### Facility payload (search and detail)

`search_facilities` (each `items[]` row) and `get_facility` (`facility`) return the **same** richer object, so a shortlist does not require a detail call per home.

Identity, location, and CMS star ratings are included (`provnum`, `web`, `provname`, `lbn`, `address`, `city`, `state`, `zip`, `latitude`, `longitude`, `phone`, `overall_rating`, `survey_rating`, `quality_rating`, `staffing_rating`, public `urls`). Decision fields use CMS keys:

| Key | Meaning |
|-----|---------|
| `tothrd` | Total nurse hours per resident per day (HPRD) |
| `rnhrd` | RN hours per resident per day |
| `totalnumberofnursestaffhoursperresidentperdayontheweekend` | Weekend total nurse HPRD |
| `registerednursehoursperresidentperdayontheweekend` | Weekend RN HPRD |
| `totalnursingstaffturnover` | Nursing staff turnover |
| `registerednurseturnover` | RN turnover |
| `numberofadministratorswhohaveleftthenursinghome` | Administrators who have left the nursing home |
| `weighted_all_cycles_score` | Weighted health-inspection score (all cycles) |
| `bedcert` | Certified beds |
| `restot` | Residents in certified beds |
| `occupancy` | Occupancy (residents / certified beds) |
| `fine_tot` | Total fines (dollars) |
| `fine_cnt` | Number of fines |
| `abuse_icon` | CMS abuse icon |
| `sffstatus` | Special Focus Facility status |
| `chain_id` | Chain identifier |
| `chain_name` | Chain name |
| `ownership` | CMS ownership type (e.g. `For profit - Corporation`) |
| `oldsurvey` | Flag (`Y`/`N`): most recent standard health inspection is more than two years old |
| `cycle_1_survey_date` | Date of the most recent standard health inspection |

### Distance (straight-line miles, not driving minutes)

When `search_facilities` is called with `address`:

- `distance_miles` is **straight-line Haversine miles** from that origin to the facility.
- `distance` is kept as an alias of the same number.

These values are **not** driving minutes or road miles. For driving minutes, use `maps.google_dir` / `maps.apple_dir` on the row, or pass the coordinates to a mapping tool.

### Sort keys

Pass `sort` on `search_facilities` (and on `GET /api/v1/nh/facilities`). Default is `overall_rating` (stars, descending) when `sort` is omitted. Use `sort=distance` for nearest-first when searching from an address.

| `sort` value | Alias | Order |
|--------------|-------|-------|
| `overall_rating` | | Stars descending (higher better) |
| `survey_rating` | | Stars descending |
| `quality_rating` | | Stars descending |
| `staffing_rating` | | Stars descending |
| `distance` | | Miles ascending (nearest first) |
| `tothrd` | `total_nurse_hours` | Hours descending (higher better) |
| `totalnursingstaffturnover` | `nurse_turnover` | Turnover ascending (lower better) |
| `weighted_all_cycles_score` | `survey_score` | Inspection score ascending (lower better) |

### `search_facilities_by_ownership`

Same result schema as `search_facilities`, with `ownership` required. Use this when the question is “find government / nonprofit / for-profit homes in …”. Combine with `state`, `city`, `zip`, or `address`. Call `list_distinct_values` with `field=ownership` first for the exact CMS strings.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ownership` | string | yes | CMS ownership type (prefix or exact value) |
| `state` | string | no | Two-letter state |
| `city` | string | no | City filter |
| `zip` | string | no | ZIP filter |
| `address` | string | no | Origin address for distance search |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `list_distinct_values`

Lists distinct CMS `ProviderInfo` values and row counts for a field in the active monthly snapshot. Omit `field` to see the allowed field catalog. `field=city` requires `state`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `field` | string | no | `ownership`, `state`, `sffstatus`, `abuse_icon`, `certification`, `chainname`, `overall_rating`, … |
| `state` | string | no | Two-letter state (required for `city`) |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `get_facility`

Opens one home by CMS provider number (`provnum`) or site slug. The `facility` object matches a `search_facilities` row (hours, turnover, inspection, beds, penalties, maps links).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | yes | Provider number or web slug |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `get_facility_ownership`

Lists who owns a home and in what role.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | yes | Provider number or web slug |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `search_owners`

Finds nursing-home owners by name.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `q` | string | yes | Owner name search term |
| `limit` | integer | no | Max results |
| `offset` | integer | no | Pagination offset |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `get_owner`

Opens an owner’s portfolio of certified SNFs by `web_owner` slug.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `web_owner` | string | yes | Owner slug identifier |
| `filedate` | string | no | CMS monthly snapshot from `list_file_dates` |

### `list_file_dates`

Lists CMS monthly snapshot dates available in the database. No parameters. Returns `current`, `filedates` (newest first), and `known_gaps` for unpublished months.

### `get_data_freshness`

Reports latest CMS source dataset dates and row counts. No parameters. For a prior month, call `list_file_dates` and pass `filedate` to the other tools.

## MCP Registry

This server is listed in the official MCP Registry as **`com.nursinghomedatabase/mcp`**.

- Registry metadata for clients and automation: [`server.json`](./server.json) in this repository.
- Search API: `https://registry.modelcontextprotocol.io/v0.1/servers?search=com.nursinghomedatabase`

## REST API (same backend)

JSON discovery APIs are also available under the main site, for example:

- `GET https://www.nursinghomedatabase.com/api/v1/nh/capabilities`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/file-dates`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/...` (see site documentation)

REST callers can pass `filedate=YYYY-MM-DD` (or `YYYY-MM`) on facilities and owners endpoints the same way MCP tools do. `min_overall_rating`, `max_overall_rating`, `abuse_icon`, `sffstatus`, and `ownership` are query parameters on `GET /api/v1/nh/facilities`.

MCP and REST share the same underlying data layer.

For REST callers, the facilities endpoint now supports:

- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?address=150+Corporate+Woods+Drive,+Magnolia,+TX+77354`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?address=150+Corporate+Woods+Drive,+Magnolia,+TX+77354&radius_miles=10`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?address=150+Corporate+Woods+Drive,+Magnolia,+TX+77354&radius_miles=10&sort=distance`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?state=TX&min_overall_rating=4&sort=tothrd`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?state=TX&filedate=2026-07-01`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/field-values?field=ownership`
- `GET https://www.nursinghomedatabase.com/api/v1/nh/facilities?state=TX&ownership=Non+profit`

## Example: Cursor / IDE config

Add a **Streamable HTTP** MCP server pointing at the URL above, for example:

```json
{
  "mcpServers": {
    "nursing-home-database": {
      "type": "streamableHttp",
      "url": "https://mcp.nursinghomedatabase.com/mcp"
    }
  }
}
```

Adjust field names to match your client’s MCP configuration format.

## Repository contents

| File | Description |
|------|-------------|
| [`server.json`](./server.json) | Published MCP Registry manifest (name, version, remote URL) |
| `README.md` | This file |

There is no application source code in this repository; the MCP is implemented in the Nursing Home Database production environment.

## License and data

Data is derived from public CMS and related sources; use is subject to the terms published on [nursinghomedatabase.com](https://www.nursinghomedatabase.com). For licensing or bulk use, use the site contact form.
