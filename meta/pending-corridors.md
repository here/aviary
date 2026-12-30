# Pending corridors

Street projects being considered for tracking. None has a `corridors/<id>.json` or any data yet. They are shown in
the "Pending corridors" tab of the street projects table on the page (`site/template.html`, `#proj-panel-pending`).
When a corridor is added (street definition, backfill, collectors), move its row to the "Tracked streets" tab and
remove it here. Project facts come from agency pages; verify before quoting.

| Corridor | Project | Agency | Status (checked) | Likely bus lines | Next step |
|---|---|---|---|---|---|
| South Broadway, Martin Luther King Jr. Bl to Manchester Av | [South Broadway Safety and Mobility Project](https://ladotlivablestreets.org/projects/broadway) | LADOT with LA Metro | Planning and outreach; fall 2026 presentation and fact sheet (2026-12-18, from LADOT's content API) | Metro 45 (to confirm in GTFS) | Define the path and sections, check line 45 in GTFS, add TomTom tiles and HERE corridor (check [`docs/FREE_TIERS.md`](../docs/FREE_TIERS.md)) |
| Sepulveda Bl, Culver City | [Sepulveda Connects](https://www.culvercity.gov/Services/Parking-Streets-Transportation/Sepulveda-Connects) | City of Culver City | Details pending (roadmap C16) | to check | Find limits, design and timeline |
| Chandler bike corridor, Burbank | to confirm | City of Burbank | Not yet listed on the page (roadmap C17) | none (bike path) | Confirm name, limits, status and city link |

## South Broadway notes (LADOT, as of 2026-11-13 update)

- Limits: South Broadway from Martin Luther King Jr. Bl to Manchester Av. Neighborhoods Florence, South Park, Historic
  South-Central; Council Districts 8 and 9; Empowerment Congress Southeast, CANNDU and Zapata-King neighborhood councils.
- Planned: bus priority lanes, safer crosswalks and intersections, bike connections to the Rail to Rail path and other
  bike facilities, traffic calming. Partner: LA Metro (NextGen Bus Plan).
- Safety: on the High Injury Network since 2017; 95 collisions with a death or severe injury from 2014 to 2023 between
  MLK Jr. Bl and Manchester Av, half involving someone walking or on a bike.
- South of Manchester Av to Imperial Hwy: road diet with parking-protected bike lanes in 2020, being made permanent as
  "Broadway Sur" (Bureau of Street Services).
- No timeline dates are published. Documents (fall 2026 presentation and fact sheets) sit on
  `salivablestreetstrapi.blob.core.windows.net`, blocked from the session.
- Source: `https://livablestreets-strapi.azurewebsites.net/api/projects?filters[slug][$eqi]=broadway`.
