# Face Warnings
**Nickname:** Face Warning  
**Location:** Eddy3D-Outdoor+ > Visualization  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARzSURBVEhLjZZdSFtnGMf/b04+1KOLmurc6kfVTNvGaj40evSoOZoYNdrGEq2jE7Xdxr7YvCkIY/COwZabjcAuKhvDs0GZDIaho+iEERkEIVDOVSjk5twIu/SmMOhNxiONiydK/UMg8JLnl//z9b7AxVVdAayXMTyk74azKIBtAJsArhjOLqSV6yYkv6hAYtGGrREzkpXA+suz6MrKSp6k63q+vb1dN/z2fNUCA5cZ1JgV6vci+I8i+Hci4r9WgX9dgUQTQ6qMYefo6OgYQNrc3MwDCBhjnVIL0GAFHg6YkfyyHPwbEfxbEZwg79ig/lwFTpDfq8A9Ag5Ooufz+VQq9UoAf8uE5KoN8Qfl4J+XgxdDvhIRJycFiGTBvqZpJwDO+dmACmDSwbAzaUHivg38Qxv4Z+XgRshCUboI4hewT//aAODG+IFLJhyELYjP28Dv2sDPg6yXI15IF0GWbVCNgAUbkkYXgWsCVK+AjR4z1GLIdJ39UcRzIzPZ0rj3STniN61QT9XEehpAHfWn/djBaYBTgDpuAZ+ygBNksNL2y4izNf3BTCR9W5a05ZCSue3vfRpra35cXJO3rVC3t7dPAIFAIP9H1RmAVgHqsAW8T0DiRn1dakqSspK7+zAs+XPFEMXj1sevdmr3G6p/+qgMiX4zdiktBS2GQ/9Qd5UAmhnUDgEbwb7ep6M+bzYiS9qsLGmxMUW7OSrnFJ8ntxRSMrcGpey9kJKZG5SyM67Og14DYCUypVN3lQDeYFAbGdQRnze7NBNJT8mStjoTSRPEZrW8aGu8fDQfGs8F/X36x7OR9IIsaXdkSVsclrRiQL0JOnVXCaCeQSXIrTEl8/58LEUu/F2u3ECXK0eQd2ci6agsaSMet24XxeeUrpgsaeSmGNBowjPqrhKAg0G9xKDOjimZ9+ZjqfCQpE3KkkZOAj5vdjGoZAa7XLnFiVB2qMuVo5pM+bzZT2cj6Wg0egLoEbBP3VUCeI1BfZMh3mS3P3lwb/XxxJCk3Z2JpMNFkDtBJTMXGM2Sk6WgkikUfio88YKC007qFrBP3VUCEBnU1xl4EwNvZEj0dTifULrICdWkvqbmiArf7+4+DPq82RDVKqhk5C5XbjoYPN52NA8uAfvUwiUAG4Naw8ALkHYB3CmW/TA9OPAXQapE8XksqGQUf59eXBOvs12/1tx0SLNAQ+Y2Y5fmpARgApIiAzdCXPSptT9amAj+TemaHJZz80ElM+7zZgnicbbrc7KktTpqdcmMLVory2VIGAGkKAOSFQyJMyEC4oNtLb8RoFATcuLvdD7rra9LdZiw22NG8qrpeA+tGYMXRFfhuhlIVjPEjRCPAN7AkJzs9ewRZKClcY/Wis/j/pfyT2lyOByaMehZusKARBlD0gihie8Xjtd0nHYXbWG6Kgt6ua7dxoDnKWAG1GqGjQKEhpGcXBeQqGTYocu+eNlRoc94FLxSK1aGFM2Jg2HLzpA0/X/pV9fV1aXW1tYKwUsum4uqmoIyHD9bLvw0+Q+N8lJSjCvF/QAAAABJRU5ErkJggg==" alt="Face Warnings Icon" width="24" height="24">

---

## Description
Visualize faces that fail tet decomposition during topoSet.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | UMCF case containing the prepare log. |
| **Mesh** | `Mesh` | item | Simulation domain mesh. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Warning Faces** | `Mesh` | list | Mesh faces flagged in warning logs. |
| **Face Indices** | `Integer` | list | Face indices with no base point found for a valid tet decomposition. |
