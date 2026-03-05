# Create Address
**Nickname:** Address  
**Location:** Eddy3D-Outdoor+ > Meta  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAAA4sAAAOLAXXLF/sAAARzSURBVEhLvZXfi1dVFMWlBzGJJEthkMSwVHqIHgrRGjWTqIfAhyyIkDAkjOmpx/ChjDLJXyn2H0SSGvZQ6Ghf5+xzr/fc+Tqj6ShNmpChQoVm+OPeL/d8YukZqa+IPrVhOAPfe9a6e6+91h037g6V5/m9eZ5Pds71eO+nAw8DM4BpwEPtdnti9527KmAi0DMwMPCY9/4p732vc+554DlgCbAQeDqEMCvP82mtVuu+bozbFvAA8Cgw18yWOOfecM6tMrP3gHcBnX3A8sHBwZecc8/keT7HOTcFuKcb7z8l8GvXrs3udDq9VVW9WpblyrIsPwghbAghbKvr+rO6rnVuqqpqzdDQ0KoQwusHDx5cVBTF48CDtyURuFrOsuwF7/3bZra2aZqtwG5gL9Ays2/NTGe//m+a5gtgferoZZGok25sgU8AZpZlucA5t9LM1pvZ9hjjDiAHDgE/mpnz3uscNrMixrgL0DNbRBJCWKxx3aIJMDWJtsw597HAvff7Y4z9wAjwM3Daez/kvT9tZifN7HiMcT9wIJGs17iSJtP+DT4eeARYFEJ4y3v/uZl9bWZ7Y4x7xt4eOJ5lWRCwmR0VWYxRo9sH7AS2lWX5jpm9aGazbq5wf3//pCzLnvTevwasBtS2B44JxMzOOef+8N5fjDH+AlwE/gTOhxD0uwiLpMlH2i5NQz65TpBl2dQsy+aZ2YqmadYB3wODwKjmLXAzu2Rml2OMvwFXgL9FEkI4lsYlTfqbptmcBJdPbowpubTXe9+XHlDLh4FTZjZiZhcEbmZ1jPE8UCeSi0VRnJAmSfgDTdNsSz6RGWdcJ2i32z1lWc7XzldVtbbT6eys6/pAXdftEEIeQjgZQvg1hHC2qqrRqqrOdTqdM3VdnxoeHi40phCCK8tyd13XG+q67ut0OouuXr06fUzkHqAXWFUUxWYz22dmh83sVIxRG3QBuAxU0kOdmNmVpMkJbVdagpbMKMcrAZRdYwSy+FxgRVEUn5jZd2Y2aGY/xRh18XfgL5GY2Zk0rkvSJsZ4FDgJDMmMZVluVKyk7OoZI7gfeAJYFkJ433u/w27U0RijVvRsIpEW0uVCEv5cjFHA6lJm3F0UxYfKLgVkq9W6sUXJB4rgBSGE5d77Dc65r5xze2KM2qg2cERrm+e51lGbc8TMDiWfyAsy2tYQgiJmiVJYUX+dIG3SFLECS4E1wJeA8mavOjGz0aSJOpIXRvXmRVHomR+S87Xi8tI86XoTXDUyMjK+1Wqpi/nAm8BakehiGpc0ORxjHEgrrK6yEIIcv905t1EBmfZfUX/rh6goCmkxE9CHRSRr0kVpIuH3xRi/ST7R6HaFELYodQWuFAbmAJO7sW8WMCmRqJOleZ4vNzMJv87MNjVN8ymwCdA4Viu7nHOvJKPOVuR3Y95S6kTjSpqo5WVaYUWAolyOT6fmvTjljl7qzuBjJU3SJ1C6aIXlE73ls865hcouBWRKYUX9hG6Mu6q0wtJGZD0yj/4UkEph/d5953+tfwBs1GkPQsFGNwAAAABJRU5ErkJggg==" alt="Create Address Icon" width="24" height="24">

---

## Description
Create a MetaFOAM Address for entries and settings.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Top Folder** | `Integer` | item | Top folder index: 0=root, 1=system, 2=constant, 3=zero. |
| **Region** | `Text` | item | Region name. |
| **Middle Folders** | `Text` | list | Optional subfolders between region and file. |
| **File Name** | `Text` | item | Target file name. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Address** | `Generic Data` | item | Created address. |
