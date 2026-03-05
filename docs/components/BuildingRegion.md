# Building Region
**Nickname:** Building  
**Location:** Eddy3D-Outdoor+ > Building  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAALpSURBVEhLpZU/TCJBFMaHTdiV5U8AZQmgCTRKYiGF2NhoQ2MgR0jgCgtobCy0Mkc3sXGjJlxjKChYKiguwW7ptDChuGJLSkpKSsq9fBuHrLOwencvmfBm5r3vt2/3DUPI1y29tbU1xIDPb/6Phf1+v1osFkeGYdDb21utVquNgsGgir33GAD/GkoxDg8PR71eT315eaHj8Zjquq5OJhP69vamFgqFESGkFY/H56lUynzP+dROvF7v9Pj42Nzf3zfT6fSk0+mouq5TQJrNpoZKAMlms7OjoyOzWq1aAzmbm5sGL8gM5bZ2d3fNcrm8TCoUCmYmk1nc39//BGQwGKioBBCIU0rNRqNhXl5eWr6iKKjEYRAf1uv1pTAGEpEEoYuLC204HNKrqyuNvS5UiLiHhwfz5ubG8gGIRCI/bN/HspNwODxhguyXJUGo0Who/X6f2l8XAyCWPRQAzWbzFyHk+wfAzs7OKwt6enqyIGwOofPzc63b7VJWCSDrAPP5HB+7/gGQTCaXAHsCA9RqNa3dbtPHx0cVlQCyDjCbzZwARVFcAeVyWWu1WhSVMMg6wHQ6dQJisZgroFQqaXd3d/Tg4OA1Fost4vH4bB0ALewARKNRV8D29raRSCSmuVzOWjs7O7NamI8HAC3sAIRCIVcATipE7essjgeghR2AYDC4EoBWRZ/bhfl1HoAWdgBkWV4JgM9OKeb8WeHjAUALOwCiKK4FMB9PvGqPB6CFHQCv1/spwO67AdDCDoAgCAaf6Oa7ASqVyoAHWH927F/UnoD3zwvycx4gSRIAjgso5/f7p6enp8sE9LwkSQtekJ/zAF7YbtadkM/nrUBRFMeBQGC06sRiTZblOR4C66gedwkhpMuLrjKUBxiVZfk5FAo9RyKRxfX1tXV6o9HoIpPJPKdSKVyZ/b29vTmqx7fkhb5iYY/H00YlGxsbhs/nmyiKMhIEQSeEZFkMf8H8i+VEUdQEQfhNCPnGb66zP9Nb8y/Vbg11AAAAAElFTkSuQmCC" alt="Building Region Icon" width="24" height="24">

---

## Description
Create a building (solid) region for the UMCF case.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Building Mesh** | `Mesh` | list | Closed building meshes for the region. |
| **Outer Material** | `Generic Data` | item | Outside layer material. |
| **Inner Material** | `Generic Data` | item | Inside layer material. |
| **Outer Thickness** | `Number` | item | Thickness of outer layer (model units). Optional; default is 0.1. |
| **Inner Thickness** | `Number` | item | Thickness of inner layer (model units). Optional; default is 0.1. |
| **Mesh Settings** | `Generic Data` | item | Meshing settings for the building region. |
| **Building Temperature** | `Number` | item | Temperature inside the building (°C). Optional; default is 22 and remains constant over time. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Building Region** | `Generic Data` | item | Building region object for the case. |
