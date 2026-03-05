# Terrain Mesh Settings
**Nickname:** TerrainMesh  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAS1SURBVEhLrZVtTFtVHMbPPbevlNKWUhjQzbZMYCUQAhKXXRMrLzMdhlGnFlidHWYTtmUj0SDfdrLZ0BiNNYptQwzXxJgZY9YPJvaDCSxqiDKLMhu6lKUB05T5kka/kMUPNU/pVWyZkug/Oek9ub3/33me5557CNl7WQgh141G4zIhZLD45n8pvaGMTh3vKFs49njP1vLyco4Qkmtvb88ZDIas3W6fJ4TMEUJYAewoPIdffVGvkvI+2qyKfOur879/1hTS6/U5vZpmAWgzK1eP2jWLuAYEMIfDkcN/AGeMYSHXixtK5Wg7IBNfHdGJd4P17KfgftbZbEpZ64zZN4erxIdtStiUOy3oom8PV4uV5RTzNyorK1MAWCyW3MTEBABQ9rey7DNwgTN9ZZH1YA37IVjLMsFa9tqIQcSDF/oqIrd8Zn/cZ/bX6viM1+vNrxYNDzXatgxqHuomClYBINlFSEUZmTp+WBm5Ma333wmbWCpoYoB87av2W+qMWVhzUtBED1mrMnmr9Pr8KgFpMMlS92YeZL/PNLHRI/qoRsF9WgxwjPYpI/PTOv/tsIElw0YmQZobbVtoglWiKazyCOXRU0J5FPMeuyqfAzJJXrX671xt8ANSArgV1rK3xjWhKx61uBMiASrUNPvJpCkAu5AJcuhoOZj9NWhlF3srIlgALJoZrhaDwzViCeC7sJYBEg/rGCAz49oQIB9P6gJuQRWF181WYwYQBF9Tpd/qtqsWs8EHGN6wywOV11RybgtZjAq6UgXLYQ3bCYFdVzwa8aPJigCUIHg03afjM3i7sOLzfdrI6yMGEcFDyQdna0K1Olmm0Bzjzw3p+CasZsWQ1bCBfThZEXjFUy5+MV3pD43pQko5tyWFPN6njQx0lC1gQA3CHug9nIHa+fl5ALAJtwFLYTW7HwSZvDOuDfk85eIhM786NzeX30jSxkIWQ/1CymbiUwAheEAKu3sb8NWskv0T5GlBEW220UxdNfcb5Pd3KBekfSJtxl+C+xkygV07m+cBi7NythvkskctHjTT9R6Bpp5y8olHuviNJ7r5pN3Kb0wOaq/dD1IC+HJWznZC3ptSBVpt9PvWJm7T4+Ljz7r4uAQ45eLjL7hlK12tfLrdxt9+d0wfKoaUAD6f5RkgEb/c39NJFw7Uc9nn3XQFo7+bJk84+cSZ/DWfhAIMQMbcspUmK/3Z0aJYvOmr9kuQEsCNWY4NHeUi1nouPezi4i+O0aUegUsd66bJyTG69HJ+TlNtTXTzkpePTY3JlwDpFfjUxHOKGEA2M/3xpKCOAlIMGLSZyZqzm0uednMr3fnGXBKQlwqNhS66AQiUYN7VStOAYDzj5BN9Ap8CxO2UJRrNsvViAA4G1txA1h4TuNQ5LxcbcnFxl5NLYJz30tgFL41tN+bSF/MK+CVkAhXI5JJXFgMEdhU+07seNvljsaWJbELNqJtbkSBPOmkCeQBywkkTUCLlAggUqRTkM0JIe3HT3cqhVJCbna0kLQEkJQAABgjeLswVcrKG06+4yV7Kqy0jd5HJOS+N4fehVi6N0AHBvYLXu9qx18rnU64h96DiSBe3geuCz7D0fys0w8cL5+9fR+G/1B9bAGl8R99megAAAABJRU5ErkJggg==" alt="Terrain Mesh Settings Icon" width="24" height="24">

---

## Description
Configure mesh settings for terrain and underground regions.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Surface Layer Count** | `Integer` | item | Number of layers in the terrain surface. Optional; default is 4. |
| **Surface Expansion Ratio** | `Number` | item | Expansion ratio of terrain surface. Optional; default is 1.2. |
| **Soil Layer Count** | `Integer` | item | Number of layers in the terrain soil. Optional; default is 4. |
| **Soil Expansion Ratio** | `Number` | item | Expansion ratio of terrain soil. Optional; default is 1.2. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Terrain Mesh Settings** | `Generic Data` | item | Mesh settings for terrain and underground regions. |
