<p align="center"><img src="assets/banner.svg" width="100%" alt="Transit routes and stops: 69,872 API endpoints for AI agents. agentpopulation.com."></p>

# Transit routes and stops API endpoints

**69,872 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 6,834 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Transit_routes_and_stops_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 69,872.

Selection rule: rows whose title contains one of these words: `transit, bus, stops, route, routes, metro, tram, subway`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Transit_routes_and_stops_API_Endpoints_AgentPopulation_part01.csv.gz` | 69,872 |
| `data/Transit_routes_and_stops_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Transit_routes_and_stops_API_Services_AgentPopulation.csv` | 6,834 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| ArcGIS organization gOGg0cADQ1uMx7iL | services6.arcgis.com | 1,073 |
| ArcGIS organization 9NvE8jKNWWlDGsUJ | services1.arcgis.com | 996 |
| Foursquare ITP (ArcGIS Online) | services8.arcgis.com | 957 |
| ArcGIS organization tuxY7TQIaDhLWARO | services6.arcgis.com | 745 |
| dimension.cbre.ca | dimension.cbre.ca | 672 |
| opendata.maryland.gov | opendata.maryland.gov | 565 |
| ArcGIS organization HmwnYiJTBZ4UkySc | services1.arcgis.com | 468 |
| data.ny.gov | data.ny.gov | 421 |
| maps.pacebus.com | maps.pacebus.com | 393 |
| maps.savills.us | maps.savills.us | 380 |

## Examples

- [ET Bus Monthly Ridership by Route 2024](https://data.everettwa.gov/resource/2i65-pmrz.json?$limit=5) · data.everettwa.gov · 2026-12-16
- [metro lineas actuales rm](https://services.arcgis.com/JZxvGBwvCaXCwa4l/arcgis/rest/services/Mapa/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Centro de Inteligencia Territorial UAI (ArcGIS Online) · 2026-12-17
- [Mission View PM Routes/Stops](https://services6.arcgis.com/gOGg0cADQ1uMx7iL/arcgis/rest/services/BusStops_SchoolTypes_WFL1/FeatureServer/124/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization gOGg0cADQ1uMx7iL · 2026-12-19
- [Diversion Route](https://services8.arcgis.com/wTVXU4bN6ebgr0vb/arcgis/rest/services/Diversion_Route_Timing_Implementation_WFL1/FeatureServer/34/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization wTVXU4bN6ebgr0vb · 2026-12-20
- [SNIC/Public\_SNIC\_Map\_SNICRouting\_View / V\_SNIC\_ROUTES](https://gis.edmonton.ca/site1/rest/services/SNIC/Public_SNIC_Map_SNICRouting_View/MapServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.edmonton.ca · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 67,776, xml 955, geojson 778, csv 356, gtfs 4, gbfs 3.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
