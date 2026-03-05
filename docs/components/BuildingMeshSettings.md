# Building Mesh Settings
**Nickname:** BldgMesh  
**Location:** Eddy3D-Outdoor+ > Building  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARsSURBVEhLpZVNSCptFMefREot8yPLKPEjKh2jjFCnotQMU4soN1lpWBC0aKErvRDSQxANJegmcucsgly8oIug2eluNoHLli5dvItZupzL8TZi2oV73/fAgzM6c37nOf/zf0Toz8ODEKqr1eo6Qmi/+8f/E0aVSlVKpVJ0IBBo1mo1HiHELy4u8iqVirNarRWEUAEhhD/BUAgEfCq7cn0JpUwm+7G5ucm8vb3hm5ubvFKp5OVyOQcAgiA+PB4PK5FImmazuQYwj8fDwzMAxxhDIaXupEKczszMVDKZDPXy8oJLpRKem5urw8ssy+KFhYUaQMLhMHN/f0+r1Wq4z0L74Bmj0cgnEgkAwM6+hEer1Zai0Wg+m83ip6cnXCgU8Pn5OQ0vBgIBplKp4HK5TGk0msbp6WmrWkhIEERTo9H829EqAAjtQkapVFpYWVkpplIpfH19je/u7jBAbm9vqcnJSU4mk3GLi4usw+H4ABgsqBIgRqOx3mg0MMdxOB6PlwcHB9+6AXhpaakYiUSoeDyOOyGzs7PNzyStpNCqra0tJhgMMnC/vLzMCpq8v79Tz8/P+VgsxvQAwuEw3tjYyLtcLroTMjMz0wJIpVIuEAiUBU0IgqgtLCxwoEk0Gi1DAcPDw9zr62sum83SPYC9vb0WJBaL4bW1NXp3dzcPkLOzs5zdbmeg11NTUw1B+NHR0abdbmeLxSIFI3x5eVkcGBhoWiyWZiQS6d2B3+//AoF2eb1e+uTkJAc7WVtbK2s0mqZCoWjEYjEaKvb5fEw6nc6D8LCTTCaTHxsba3wmh9U2JHa73T2Qi4sLfHBwkPP7/XQikaD29vZosVjcFEQ+PDwsrq6uVl0uV9XhcLA6na4eDAYbsNtKpQIAMOEvAEmSXyAWi6W8srJCAwQ0MZlMrF6vb+j1+lqhUGgZSTDW/Pw8t7+/X5+cnKyTJMmC8AD5HNlfAJvN1oYQBAGTwkciER6EB8jOzg7/+PjIT09P18fHxz9IkmQEnwjCg+OFdoFZheQtgNlsbkOcTidP0zR/cHAA1RVJkqTn5uZaVft8vipoEgqF6HQ6Tf0O0gMwGAxtiJAMAFartTg1NcUI33m93qowwslkktre3i5+B+kBaLXaFsRkMlFCsmQy2TJYKBRqXcN3bre72m3GeDyeOz4+pjshPQCFQoFVKlVOpVK12/Hw8NBecA9rfX29KgjffawcHR3RV1dXOYD0AEQiURkgsBMBICxolXANYymM8HcQaJfL5QKjfQG0IXK5nBoaGmJhBEdGRjhoDUwUrMvLSxCd6fRJJwQ0sVqtVYRQ7nd/Nsq+vr6cRCIpw04mJiYok8lUVavVcFRQSqWS/c6MALHZbEx/f38RIWTpTvpdeMRiMT08PEx3TpfBYKC7HQ9mlMvl4Nj2ufM3cTowMFDW6XQUQHQ6HS2Y0el05hQKBRzVCYSQpPvFvwmlSCT6IZPJqmNjYzRBENTIyAiICEfyt33+r2Hs6+t7EolE//xpnyF+AqX+jNxmkTHnAAAAAElFTkSuQmCC" alt="Building Mesh Settings Icon" width="24" height="24">

---

## Description
Configure mesh refinement for building regions.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Feature Refinement** | `Integer` | item | Feature refinement level for extracted edges. Optional; default is 4. |
| **Surface Level Min** | `Integer` | item | Minimum surface refinement level. Optional; default is 3. |
| **Surface Level Max** | `Integer` | item | Maximum surface refinement level. Optional; default is 3. |
| **Layer Count** | `Integer` | item | Number of prism layers to add. Optional; default is 2. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Building Mesh Settings** | `Generic Data` | item | Building mesh settings for snappyHexMesh. |
