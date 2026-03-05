# Terrain Region
**Nickname:** Terrain  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAMJSURBVEhLrZVdSFNhGMffbbg5j2e63Pyc6TY/AouGoQW7cBZ64Yi0wnTtwo8QpRsvangTPWjDkxSdPubZaUQn8ELpZhcS3mlf2HeEiITIiC4kIkZESHSxeogjx/fsLPv4w8MZ57zP/7f3/7xnI2T7yj9az/acbsobxs/0w3/SXoexPdZr475EnHCt2yZN9RfzCKPX/bGONOR4zvpZ+CSUQ1KogM+CE5bHdnJfI27YiFTDxDE73+RmfHTfb9XWkFPce5AZng0V8B+EMvgolG9CrnbbJNyJDFkdc3Ln/AVACKmkfdKqrd7UM3nKwr8TiuC9UALrQgkoIUthB4c7UUK+RarhwZkKvu+AZVBzPvtrDb6R4zn8qlgAa6IdEoId0kEuB6ySHBcN+R6phen+Ur5lF9NF+/v6Wkzx+fE87q1ohUyQV+FiTjkTGrI25ubCh+3T6LkFsCSycH2IiY4GzVImyKWAVVLORAm50V0ozQyURHEnKsAbkQWELIt5gJDIEBtNB3kRLuTowU8N2KN4fJU7UQFeiwwoIRjXaJCR7oYsvBJyMWCR5Ljuhew8ziTd4FWAl6IZaMiKaIWZkIW/EMyVHo3v4BDyJGzjnoULuYlAnjQbsvNacakAz0UzaEFwJpNDbDQczJVOeLPnbg7mR+nTRUNUgKcxE2SC9Ldkxx2lug2stnrTAu4kE0QFWIxlQTrI+aBZcpXp15ubSaqzk6Tw2tpKUjVOfTLUzk5rQVSAx7EsUELujGTze9z6FY/nl7FcMgirsZGkdrsMiVuD+VEaogI8jBkAIXEuizu0T79QU0NSHR1bzWkAFq6pqyMpX51xUXmEVYD7MR10teriVU6SxAhoYy2AXH4/Sbmduo2TXvMcQmhAu8tBEl6vupEuLYDyeVWZYR09lQAUuFwkid+EbqIN6HtyYS96oJfWryrevKKVvxZAnoPZTG5rGdOqxMXYRJvRADxJRiOZJ4R4aJPtyMeyZB5NaABeGYYk0mX9N+qxWkkSTfG9KCrazPm/CrNFU8x5e/+/P/UDRGGSZsemLVcAAAAASUVORK5CYII=" alt="Terrain Region Icon" width="24" height="24">

---

## Description
Create a terrain region with materials and depth settings.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Surface Material** | `Generic Data` | item | Material settings for the surface layer. |
| **Soil Material** | `Generic Data` | item | Material settings for the soil layer. |
| **Surface Depth** | `Number` | item | Surface layer depth. Optional; default is 0.1. |
| **Soil Depth** | `Number` | item | Soil layer depth. Optional; default is 1.9. |
| **Terrain Temperature** | `Number` | item | Initial terrain temperature (deg C). Optional; default is 25. |
| **Mesh Settings** | `Generic Data` | item | Optional meshing settings for the terrain region. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Terrain Region** | `Generic Data` | item | Terrain region object for the case. |
