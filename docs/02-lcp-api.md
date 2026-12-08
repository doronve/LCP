# The LCP API

Documentation: https://lachmann.github.io/lcp_api_doc

## What it offers

- Base URL: `https://www.levantineceramics.org/`, all paths under `/api/v1`.
- **Authentication:** every endpoint needs an API key sent as `Authorization: Bearer <token>`. A call without a key is rejected. The docs don't say how to get a key — ask via the Editors/Contact page or a contributor account.
- **Pagination:** list endpoints take `page` (default 1) and `per_page` (default 100).

### Endpoints

| Resource | Read | Write |
|---|---|---|
| Wares | `GET /wares`, `GET /wares/{id}` | `POST /wares`, `PATCH /wares/{id}` |
| Vessels | `GET /vessels`, `GET /vessels/{id}` | `POST /vessels`, `PATCH /vessels/{id}`, `POST /vessels/bulk_insert` |
| Petrographics | `GET /petrographics`, `GET /petrographics/{id}` | `POST /petrographics`, `PATCH /petrographics/{id}`, `POST /petrographics/bulk_insert` |
| Kilns | `GET /kilns`, `GET /kilns/{id}` | `POST /kilns`, `PATCH /kilns/{id}` |
| Shapes | `GET /shapes`, `GET /shapes/{id}` | — |
| Sites | `GET /sites`, `GET /sites/{id}` | — |
| References | `GET /references`, `GET /references/{id}` | — |
| Periods | `GET /periods`, `GET /periods/{id}` | — |
| Period categories | `GET /period_categories`, `GET /period_categories/{id}` | — |
| Images | `GET /images`, `GET /images/{id}` | — |
| Functional categories | `GET /functional_categories`, `GET /functional_categories/{id}` | — |
| Contributors | `GET /contributors`, `GET /contributors/{id}` | — |
| Citations | `GET /citations`, `GET /citations/{id}` | — |

Write bodies use fields such as `name`, `ware_id`, `period`, `site_id`, `shape_id`, `privacy_status`; vessels require `inventory_number`.

## Gaps

- **No documented filters** on the GET endpoints: nothing for period, site, location/coordinates, bounding box, radius or country.
- **No documented response schema**, error codes, rate limits or terms of use. Not yet confirmed that site records include coordinates (likely, since the site has a map).

## How a radius + period query would work

Example: "all ceramics within 15 km of Abu Ghosh (~31.807 N, 35.110 E) in Late Bronze I".

1. Download all sites (~1,600 → ~17 pages) and keep those within the radius (haversine distance).
2. Download the periods list and find the ID(s) for the period.
3. Download vessels and petrographic samples (~59,000 vessels → a few hundred paged requests) and keep those whose site is in the list and whose period matches.
4. Save as a spreadsheet with links to each record.

## Without a key: the Interactive Map

Filters: site type, country/region, period, date range (BCE/CE), shape, ware. Good for exploring, but there is no radius or area-drawing tool and no visible export.
