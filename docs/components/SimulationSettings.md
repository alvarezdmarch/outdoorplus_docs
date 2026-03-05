# Simulation Settings
**Nickname:** SimSettings  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARqSURBVEhLnZZ/TBNnGMevXK/X0nS0FccSmBQc5adCQVAZrLcmHaACVSeyLYSy6UA3RxERVkh80VDPiLQI2jpWe8YY6ya0spnJJitjYWzzRzObjcmGddkS/uyf/bPLU73luMLY/CaXXN67PJ/3/X6fJ3cY9t8lLyQqjFpJgwnuOesuDMN8GIYZOWv/T6m42rBf2ktfUPiRXTGHXsTzZuOx57rgGUIoAnoKARmeXqurlCgu2E3uRZcTvkCuBB9yJsyi9XiB32q1Roo1W8IqlSri8/miAKPRGIWYTCb2fmWIFst5YbtQa7LEd9uuya6iKzLPP5C89RtDoVAoWhTk9/ujEO6ay+UCAFgZq/K4HGMX+abtM6kVeaR2NCpzIS5kN/m2G3YJqtBVhXOI8lmduMWrTiwKQmGQUqkM8uti+XgydZAos30l6UQTkmPopvQk4kNKiNIpeZxyEXYNNhkkh9yQyZAiiAbXLKJEPD0YDAZZizxcm6g3hLneT8i3aJ+kFS0HaSYbGTbQJ7uvDEMmbPAA2R7f6WYzAVEUxQaPUbPkXmQhXnUcEb7CLAfpEr/roCgqwkIMBkOkX+amuZBC0bYpAMAF7yUlJcEpngDukLUIIDNkIwLIcVG1gw+h44/YSvGiKfAaiqjxXD9A3pOedJSJDLeKNZvDAH9NVxXmh0zdIyoQFwJ2HRbqmA+ltRcbFXpvv+zAEEBqCb0X/AcBBE5So98ZAt/ZToIW5rcp9ROhRVzIgLTSUSffNKFL1gT2bN3xu05R+H23rGEkMy0jukuPxxNtR1YQLoABAmCYwSWAALEZAcQtLh+oScj8VqfIuNtctvOBub7lYVVGaaAmmwoclFe7y/ENUwUFBZGsuHR/LVHpZTNJVqaEKsk9XnVaZjhdqV6EmksAc3g+YiHD4hL7rudzp98p3Rbo3rUv0NfQ/mBI1eT8VPK+pVW0g+F2Fxv8OjxtjjvxMYCHeCZiIbMSbV+zRvfjYKt5nm45Ou82W++P99hnrmcfPtcmqmD43QUtfF56luZOfAxgAU9FLITO1I5dMJ9YOFRTv3DjzMjcD5fGA1/XWa7cJvcdh+D53bXcxMcAgoIkBJCPi/SjI2b0aKi9Ozg64AhOO6/N/XZ98v4fzluTt0vaz680J3xIDOBPQQK6auq4O+FwPj7X2fN44IOORxPWj372n3B86dMdcN4k9PQMWdfbIdzKfEM2o9UgMYBxAWH7q+/U575hxy+jltO/eve3Td5YV2afxjWWe0R5L9vCncJNDMzJv0Hs0n6aD8BexjBqUECcmn9pw5lp1cbhO4IUCzd4dk7MwnyGHcblIEfFjTZNXFb9kuIcyasxwjgmkNJsJnxIjzCX4U48CxkUN9hqhSX8z+mKUjVhEtN3gkSaD+nB1Qx34sfI1+kmvAipsTVZ/CKrKhUTbmkVyJac5BiexrB2teF5tiI8aanXz6I8TGQ4K1hrA0ivIIW5hGfT+ri1z/4XsYLkFZjMWCyQQguq+A9X0t9UVeRDIV+vDgAAAABJRU5ErkJggg==" alt="Simulation Settings Icon" width="24" height="24">

---

## Description
Configure simulation control settings for UMCF.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Write Interval** | `Integer` | item | Write interval in time steps. Optional; uses solver default if omitted. |
| **Write Format** | `Boolean` | item | Write format: 0=ascii, 1=binary, 2=compressed. |
| **CPU Count** | `Integer` | item | Number of CPUs/subdomains to use. Optional; default is 1. |
| **Initial Solid Time Step Factor** | `Number` | item | Initial solid time step factor for UMCF controlDict. Optional. |
| **Min Delta T** | `Number` | item | Minimum time step between iterations. Optional. |
| **Max Delta T** | `Number` | item | Maximum time step between iterations. Optional. |
| **Min Fluid Iterations** | `Number` | item | Minimum fluid iterations per time step. Optional. |
| **Max Fluid Iterations** | `Number` | item | Maximum fluid iterations per time step. Optional. |
| **PC Equation Form** | `Text` | item | 'pc-based' or 'mixed' (default is pc-based). |
| **Damping Thickness** | `Number` | item | Blending coefficients: damping thickness. Optional. |
| **Alpha Coeff U** | `Number` | item | Blending coefficients: alphaCoeffU. Optional. |
| **Alpha Coeff T** | `Number` | item | Blending coefficients: alphaCoeffT. Optional. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Simulation Settings** | `Generic Data` | item | Simulation control settings. |
