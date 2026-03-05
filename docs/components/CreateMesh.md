# Create Mesh
**Nickname:** CreateMesh  
**Location:** Eddy3D-Outdoor+ > Visualization  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAS8SURBVEhLrZZNaNtmGMf/+rLkeG5spUmTdGnsxlkS23Vt2flQ7NYftZukaZasSzdGty5jsDYw1lwGhV00dpgvo4EeajZKxHbpZcx0lJlenEsJGIqgIAK56FLw0UcfPR4nYqm9jkL3gDHilZ7f8/z/et5XwJuHB8C9/v7+KoC1zsW3jY0gi/JCLtc0DKMFoBWNRlter7cRDAYJuANAOwJnjp6hfyrq9SEDc6cZ6OsO6F9JKHk8nlYPgwYBfBz2h1hYAoM6QQiWyWRadA/BNU2jQv7ozNmOUWDQATyY41H+3gntRxe08T7ZGpa9jU9F6AEWBkEKAiofCCgDoC7uybJsEcDn87W2trYIQJ11hTbOovyFiOK3TmjfOaG974BOD2Z5lH9woVh0odjLoL6xsdGulhJO+P1N6obkPJKKALZcQA+w2Mfgr0UB21+K0DZFaHec0G6JKA7K3obEoDHDo+KXvXWC0Y+qJAhJ9acb2m9uFOcFVHoYPOgEZE6y2FsQULwuQrshQrMhAb+/SUmoSkoa6JOtWR4VSkTXYQ57lMzPYf+hG0WCpAXsdgGmOOgKh9J5HvpxiA0QGTQ+l7BNcpEnfhZGaOxs4xcXtEUBZSrAxaDxtRP6HSf0LkCAg35JgLYkQCPIvIASQa4K2J5kUSGtR2RvnSBk/ElPb3OCxd59F7RNCaUPRTwSgCZ5cVlApQvg56BfEKDZkIKAYoKHbnsS4VHu8/Q23QzqSw7oVPFFHmV6hcl46uQbepUPjW7PyvGBzJxhoM9y0F6BuKX78++Iv87y0D8SUbzsQIkDmrbJSR7lCIfd8xx2gyz2BlhYhZlEnbqtVqsEoNf3EDDEQI9x0Agyw6E4Pfru0+v5bC0bV8ylicATgqR46DKL/Z2dnfYg2YMVHDvbWJ6bsU6ysEIs9sh4ghxN9yFggIEe4qCFB0+V1Uj4xWJKNTavr1fnwqGDj/PZ2tJ04nluZHiPKh5mYQV5VOw5sYfxJxc08oTkemUG6KKHwe5s5FxtPq6Yq7lsbSGpGum4Yt68uvxsQZ05uJZJm5/ks7XE+PjB6oDnIWl/y/nPMHZCugAet9uciyumGlfMS0nVIEg8FLRWMmlzPZ+tkVwrKdVIxaJWIa6YV85NVVfc0s/rIh79G6QLcKpPNjJJ1cgmVYMghVTSSsYVcy2frS2kDrtZTqnGajpt5mk9rpif5bO1ucH+6jUHSjdF6MchXYDTQ0MvLiRVo5BOm2lVbXdCchGE5LIhyVjUok5IrrWUaty+uvwsFwm/oG3ltoTt2xJKBOkCSIKwH5ycrBGEOrmSy9ZySdVQwqEDuxMCzMeiFslFxhOEOlECY5a9d5FcNHSdAIo1Bii7JOmxEjlXOw4hTwhykTyKRa2llGpkyKu40jaeADSMN0QUJ9n29r3VmdwOOoHu8kB5ZGCgMj+deE6eLOeyNYJcJqkupA7CgbE2xDY+5h816cQT0N5F//sUOwofA2y7JcfTyHuBJwSxO0lEIi9DgTGLPMlPJ56fPuE2RaZ9ckU7k7xJZHhAlyXpcSI4VaVO4pHIS5JLOet/5mDaW/X/8gGw4WBQHfGe+H3cd2ZfZGCwwN3Om942PJSUOdTZ17n4uvgbccnYt74eelwAAAAASUVORK5CYII=" alt="Create Mesh Icon" width="24" height="24">

---

## Description
Create a visualization mesh from polyMesh point/face data.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | UMCF case used to locate the mesh data. |
| **Region** | `Text` | item | Region name to visualize. |
| **Face Indices** | `Integer` | list | Optional face indices to visualize. |
| **Run Mesh Generation** | `Boolean` | item | Generate the mesh when true. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Unified Mesh** | `Mesh` | item | Generated unified mesh. |
| **Mesh Data** | `Generic Data` | item | Geometric and topological mesh data. |
| **Number of Faces** | `Integer` | item | Total face count in the polyMesh. |
| **Number of Points** | `Integer` | item | Total point count in the polyMesh. |
