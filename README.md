<p align="center"><img src="assets/banner.svg" width="100%" alt="Chile: 19,906 API endpoints for AI agents. agentpopulation.com."></p>

# Chile API endpoints

**19,906 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 136 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Chile_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 19,906.

Selection rule: rows where `country` is `CL` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Chile_API_Endpoints_AgentPopulation_part01.csv.gz` | 19,906 |
| `data/Chile_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Chile_API_Services_AgentPopulation.csv` | 136 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Ministerio de Vivienda y Urbanismo - Centro de Estudios (ArcGIS Online) | services3.arcgis.com | 2,810 |
| Universidad de La Serena – PROMMRA Agronomía (ArcGIS Online) | services8.arcgis.com | 2,583 |
| Centro de Inteligencia Territorial UAI (ArcGIS Online) | services.arcgis.com | 2,073 |
| Departamento de Ingeniería Geoespacial y Ambiental (ArcGIS Online) | services1.arcgis.com | 1,923 |
| Instituto Nacional de Estadísticas (ArcGIS Online) | services5.arcgis.com | 1,020 |
| Municipalidad de Valparaíso (ArcGIS Online) | services8.arcgis.com | 987 |
| Instituto Iplacex (ArcGIS Online) | services7.arcgis.com | 912 |
| IDE Región de Atacama (ArcGIS Online) | services8.arcgis.com | 451 |
| EFE (ArcGIS Online) | services7.arcgis.com | 280 |
| Sernageomin - SDNG (ArcGIS Online) | services1.arcgis.com | 271 |

## Examples

- [Interfaces of perovskite methylammonium lead iodide with cuprous oxide](https://datos.uchile.cl/api/datasets/:persistentId/?persistentId=doi:10.34691/FK2/NYDJ5T) · datos.uchile.cl · 2026-12-16
- [Indicador de conectividad - Escenario 1](https://services.arcgis.com/JZxvGBwvCaXCwa4l/arcgis/rest/services/Conectividad____AMSA_EVU_WFL1/FeatureServer/11/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Centro de Inteligencia Territorial UAI (ArcGIS Online) · 2026-12-17
- [Cota 30](https://services1.arcgis.com/PRbPsCbRWXrN5OXD/arcgis/rest/services/Puntos_de_encuentro_y_cotas/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Departamento de Ingeniería Geoespacial y Ambiental (ArcGIS Online) · 2026-12-19
- [Afloramiento Piuquenes](https://services3.arcgis.com/pUktM9ipFV3IMeyf/arcgis/rest/services/WebMap_WFL1/FeatureServer/20/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Flow Hydro Consulting Chile (ArcGIS Online) · 2026-12-19
- [SM01](https://services5.arcgis.com/hUyD8u3TeZLKPe4T/arcgis/rest/services/Insight_SICVIR_SM/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Instituto Nacional de Estadísticas (ArcGIS Online) · 2026-12-20

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 19,903, xml 2, gbfs 1.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
