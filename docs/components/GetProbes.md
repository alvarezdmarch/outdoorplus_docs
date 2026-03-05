# Get Probes
**Nickname:** GetProbes  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARuSURBVEhLpZVbTBxVGMfncs7OLsMWEJAKjdBwv8tlgULZ5ZJll3LZZbmzwLIUWkIUaEVpKsihSevEW6dYZWvTdNQaRxPbkxrjGGM6Pug+qCGmD8QHw4MPPPLYV/3UNdtZCDT9P+1kdr5fvvP/f99hmMMrsRK7JhyWsQX4bXz5VMrk87zT4pp0I2mTbCRtkdPx1+Vy3DVh/N8Tqx7bXugVBsknCd+Q2wkPyK2EMIlA3kvaJj1xq3I239Bk/O5AOZiiox3IsXAl7jX5c+tn5FPrvX0hq4m/SC7LK4RhmCxjnT3VyBVNXBBG5K/Eq+SeuEG+tN4mB0GuJe+Q+SOabBPGZvb1p5zPaJrFJ+XvLEvkW8sq+Vp8gxgha3GS3C700f0g7yTvkrH4O3Iudg4Z6zcNo2L6heCXHljmiRFyU7wstWK7dkaYUtatNyQHdmsBy6KyF2Ql8aHkjltToeZjgLAwSK7g5tAisivREB+y03HTKXXWNKyMpPdpQyVD4QHBry7ErYTcwgB900r/T9eweFmZtN4KQScxgJ8FDwHIj0KAAGQKNajtqFRzowrtRVOPMm7qUP3pXg0gnbiTTllmFTguO27Xqkwt+qhlWYnuJAbwK3YRgCyhaqWWSw8D5DxqUc6ZXMpIm2+nissLRzzxYDcd9A0+6hA8NGh5SZkTL4Wy+dLNaEgM4GO+Qh7njtO3sC0EnXRxudqgr//RFDqhAuSq+bTc+Gzl5rCrb+eC+UzorBBQwJNup3e3jK8Og/EX4z+UT5q82uIRVY4GQKzIHJuh9rBHtWVUrPi5HDqDStUlVKsMoTLan1av27l8vZrLDjfypXoFlx+eKhvXoROAgCdwXL3CtOoW/NRpHqdQMxJZLzxs8eVklT+uvO4d3fSyGdp97JSgE0jXfNfY1ilUoq2afKGgqUVtQ9VaT6Fr04OddEN8W4IIN2On9vLo4nbAcv6fdP0HgNr/HlE7K+qTbCp9iGvJb9hB6lKytkbaPDsUd0pg/A/CWdKUW7Vdm1O+Ex1hV0HzVreze/cDcV2CYewQfLQGO/QYD/7gM8n77HMhgLRxz+jv8sWhZVSoeLnntUV7fzgyJ5CufmSjC03BMHRy0RwMgSf1vE1vwS0aDCNMfAxgm00jAPmdzyeX2GNKgE2nYDwc11xpq+7nCuhdoU+aRjXqAKqkM2U+HSK8bB4N9aBmOmsaUaLXSgzgTzaBREO+5wulXjZFW+bzlEiEm3MqtsuyC3bhuGAYJ5FD7UMn6F5rJQZwn8WyEQLG3+GLZEiXk0vTwXhIF8wJpEsVgpJxrQAEjDcCmAaGabrOYmkvCBi/wucoMCd1XGr4Jm6VI8Ybd9er5oBcwRXELLuIErsYPHGXFaW9IJAumJPotRKBXDOPyR5Uc+jrNCvIWBZ+YlMkIyTaE4CA8UG+iuQxyQXGIgcqk0F186z1sU5gGKETgJzjS+QqPu3Jr0yjShiTd51NlQGyxh5TPuILJSeX+vSXvkGJLsY6YWPFw9+/f+svwx84TjrqsYIAAAAASUVORK5CYII=" alt="Get Probes Icon" width="24" height="24">

---

## Description
Read probe results from a case and field.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | Case containing probe results. |
| **Region** | `Text` | item | Region name to probe (default: air). |
| **Probe Name** | `Text` | item | Probe set name to read. |
| **Field** | `Text` | item | Field to retrieve from probes. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Time Steps** | `Text` | list | Simulation time steps. |
| **Probe Values** | `Generic Data` | tree | Probe values organized per probe point. |
