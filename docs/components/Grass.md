# Grass
**Nickname:** Grass  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARkSURBVEhLnZVtTFtVGMdPgb5cyoVeWt4KG2ChkEKZUhW3BtZNOlHGrDDk/W2FBtQ4WRxBE/UIIs3CHJtiKV2kMQamfqCJU/sNFrI0xgHDZeGDH/pxMcbcGGPux8c8V+526UWDPsmT3pyX/+88L6eHkIObobma7X/1eMYb+J04+V+MEkI88oEjBRpPaMDk/2OumF7rMIW/8ObOIky+ZtdwLJ44mGgozhNCVpxlWtfFRpb+FjhE+UAh/T1QTO9PHvb/OWehwlwpvdSSNXvconft7kNx2P3d11BYXJzLJTdo1SrBnKPlF32Z878GDj2EXO0whTESCfLzZLG/Kl+7kmVOQ/EriaKJtkoI2Tp/Wh9eGDbM257Kg/IqoyCH3Jsq8GMkEuRLX978kWNmodxuFFodaeO7h1wkhBTtUa4pS3aNn02d5TK1QlmVUZjuTA+3O3XRxuHqPZDLnVxYni6rNZ1/6eIzMFrPRS7UcxGMJFWTFNsjjtRzbm1kdTrDP+phbpzoqoC6F0thyJ0aKbfo4+9/1wYotDmV60eX0vWsTRcbvf4C5FeahPP1XOTJk4WQn6PjLSY1Flqqzd+Ae0GWfjyin5/oZsKlltT4B+s9IqSuQhOr8Tlg8isP2ApSdmY6uTBG8rkvax7nR262g4FJ4vG78kQh6NQqAV0B2A6yFCH3gxn0rFMTdfgcsLDtBUyX8XC68OHWILSMPAFvedgbvwTyaWWJPj71fRvgOhTvveKGVFYDmZxOwLooAFtBPZVDMIrX1vrg+u1ucWPbUgtcjb4MrgpN7OaYcRZF390cgtquSvCv9wBrZsHdXQF9TjaK3aUAbAQZKocMuLURF3XBR3cHoWesBk7NnIJrd71iwRurtWvTX3tEwGfbXsAU9k/WQZHdJEjdpQD8GGRoIqT8uWLh9Q0fLP10Dpovu0XB4claMFqNMLY5BG9vDsGbt3rh2JlS8C43w0mbLia1sALwQ0hL5ZDsDNUDllHxvjs+8eRYj1fu+MSU2TvsgDW5sDEEA990wMx6D1ibrBAdy5mVWlgBiIXUVA7JqzQKmNemYJN4cowCAZ9ue8WTIxDhmEKMptrG7shvvAJwO6SmckhJCRPvWm6G1oXTIKUJhSe2BkUgiuM41gAP0eVkothdEkQBWA8lUwkyPJ4SMVQRoWWpRUwFiqEopgS/Jcc5BGKrtvVp1x4E8qgEUQBuhVT0nQlVuMqrimd3EeDqCWAXYfjoKIgpkgPw9BhFdrURcE9JbxL/yXsZYYQoAEe7yRYukjzNQcDsMO8RlAMwGix+/2o/6B57tA/d2Z+ykwggjIV4uAYinl6KAC8T9r8ckgjE+fSjj8QzGwjPWAm+evuaQW8n1HiG8FmtBJ7Hm7ncrBCWO7as0UNET3ta/Js+0HNahIuL7ZkPi/xPbihlIb2WrKoLyeOJIgexxdFv2xWikmN77r7h/9uwUPjKrao0hNfkEEjhCCTrxTcbx1cOmpKDmFgfxrLPc/gv9hecDtfK0CNadwAAAABJRU5ErkJggg==" alt="Grass Icon" width="24" height="24">

---

## Description
Define grass patches and parameters for the terrain.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Boundary** | `Curve` | list | Closed curves for grass areas (projected onto the terrain mesh). |
| **Drag Coefficient (Cd)** | `Number` | item | Grass drag coefficient (Cd). Optional; default is 0.2. |
| **Leaf Area Index (LAI)** | `Number` | item | Leaf area index (LAI). Optional; default is 2. |
| **Leaf Area Density (LAD)** | `Number` | item | Leaf area density (LAD). Optional; default is 20. |
| **Evaporation Sides** | `Integer` | item | Evaporation sides parameter (nEvapSides). Optional; default is 1. |
| **Beta** | `Number` | item | Beta parameter. Optional; default is 0.5. |
| **Beta Longwave** | `Number` | item | Longwave beta parameter (betaLW). Optional; default is 1000. |
| **Soil Albedo** | `Number` | item | Soil albedo (albedoSoil). Optional; default is 0.4. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Grass Settings** | `Generic Data` | item | Grass settings for the case. |
