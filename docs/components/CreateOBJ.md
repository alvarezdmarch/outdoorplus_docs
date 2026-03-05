# Create OBJ
**Nickname:** OBJ  
**Location:** Eddy3D-Outdoor+ > Visualization  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARFSURBVEhLrZVfTFt1FMe/v1vKLe2ApoBR1BXaso3x35gNxUWMEDAjrOjtxiT8KdsUBomXdmOkhsuPmmjFgPVfQMzMVaPgjaQNpgFJzN0LIdnLHkn2wuMe+8gj5nRccm03Z6Yn+aU5uf2dz+98zzm/H/DvzWkHpmwMiwAaD9f/ZkOnBSSn7Yg7GR60trYe0PJ6vXv0rbGxMePTL/m0gXwAPDvQ38wFND/PoEr5UL9ygLdYsen3+w9OCrj3ihV3hoaGKEj6MFiira0tXVZWptNezvnjAW7g2XxgsTkPydkC8E8c4PMO8FIBexR0wYHYSiF4b0d7JhuCGlkB+Jxi/BOAVwlIBkXEbhaAf1gAbkDKBewSIOZA7IdC8O72tszpabkEPDhZWbnv8XjSmSDZADvQWcKw0WlF/IoIPiqCf1AAbkDOVHn3bAxpOu2pEtfeCwJ2ZVk+sLOHEpUL2DvT1LhPdbAzLB7KdwRoLRWw02FFLCCC94ngBuSiiHhnadFaVWXlfpWAnRMCdoxTN5S5dt8RsVpRUZHx67yetIMhTcEPG6DiCFBtgfqSBUsNeVAJ8raIWI/HrX05NpJKRRVt/PWW1OUi23J3PlSjJlT47xzgJBfV5H0RasSOpT+KMydvPZKHHJ8F6ptW8Les4DXOwj+vdp3f/i2qaImooq1HFY0gK7fCif6G2o2rNsTNkFEblgZFqARZKwT/vfARgEoL1CaHbfnSuZbUT7OK9v10JDEfkvXbkcmUGbIUkvXFa8H1YJVbu25DnFr4Iwdi5kwIkgM4zqC+XFtzf+FGOKHOKhpBfplVtG8jk6mFkKyvTEcSBFlTIomkEklc6ey41+4qTj1OrhzAcwzqtYCkTwwMbI0GJN0M+TWqaN/cDG99EZL1Yf+F++FAz/ZmVNEGfG7NPCdmSA7gGQZ1OCDpizOKtjyjaCMBSb81OLBlQD4bG0mFLkr63PiobsjV53Nr5jkxQ3IAJQxqMCDpX88omgGZvxFOXA9IerDr/HZsbCRFmcRDsm7UpNfn1rKH0YDkAIoY1IGApMdnFM0MuT2raAQxMqHCG90l+dyaeRjNkByAg0HtD0j6/IyiZUPMNZmbkHXKhCA0J9kTb0ByACKDejkg6XMkTRbkvYCkUyYE+XRC1o3Cd3vc2qOuFYLkAAQgWVddrUfC4UQ2hLrLkOvjCTkj1+S7lzZePSb+aL5WDMigDfFsAJmfAclSZ9Fab09Pygwxd9d4f//drob65BtWxC5Ywc13V5+I2CkBSQBydnDDnACm8oDNE+7j6+PDwXWCGN3lf60l5bOLq+es4Ma1YkDoxbMi85xSjCdaBQPi+Qx3muvrk2fr6+56XcU/11jAaeLPWsANSG0eVDvDytO+0a15gOpkWHqRgXst4DTxTRbw0xbEjzFskLTZm57GhvIZ9HKGWAnDajFDUgCmsv/0X81JQdlDnY8ekifZX3/CMQhAGjhbAAAAAElFTkSuQmCC" alt="Create OBJ Icon" width="24" height="24">

---

## Description
Export an OBJ mesh from a polyMesh description.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Mesh Data** | `Generic Data` | item | Geometric and topological mesh data (UMCFMesh). |
| **File Name** | `Text` | item | Output OBJ file name or path. |
| **Face Indices** | `Integer` | list | Optional face indices to include in the OBJ. |
| **Write OBJ** | `Boolean` | item | Write the OBJ file when true. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Output Info** | `Text` | item | OBJ export result message. |
| **Mesh Data** | `Generic Data` | item | Geometric and topological mesh data. |
