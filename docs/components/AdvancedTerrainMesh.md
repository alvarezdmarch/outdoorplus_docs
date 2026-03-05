# Advanced Terrain Mesh
**Nickname:** AdvTerrain  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAQjSURBVEhLpZV/aBtlHMbftMa2a9M0S9b0d5PWFko3dXVdneLMxLZo25l1tWti2M4N02xumI6sHWyTt7ZpD5lrpssuaYXe/nEZCC0DtUNmyobGiTP+oIYRRzAyOnESnIwSCESewJXkkmB1Dxw5cu/7fL7f73M/CFm7dE3lUq8sX8IRQkrEFx9GmrLi3NmzBhX/vkHFB8ZqWUObbJ4QQsUL/6tKFOtyju9sWbf4J1dNI1wtXbJXsX87tfSBs556bVWOrdr8zwghevHGtYjZ1iD1fmsvY3/nKukfXDUFZMqo5P9yaqkAWXE2UKehlH9sw6MX0anYJJN0G2se4actJa7fODW9w5XTZa6SCpDv7RUsOhFDos4Guv8Z+YK8QMJmy0dTppA4DrTnz992K2mI20B/5dRUDDltVPDCuDJBbo/Vsz0bixYIIdYU99rSHKtVn+e55VbQoFtJs0G+s5exwriyQT42V7hebSlexDRWAZ0tUmbJLaejpgLeebDQlQ3yrlHOJ2eSDEHo5wylfHBMy3IGNZ8CaG+RMj+5ZRSQq5My9h1TAX9puNghhnxjL2WTMxEguIWv2iocycGnAX5wF1IBEnDLqWe4yDFuKuSvT65nBciksZhPzuSCWeV6z6jgxeNCJyJADuN3F1IxBJk4D8pc46YiHpCv7CoWnVweVjr6tlf5EHqmceGBTAW05jA33QU0G6R3e7mvu71teWJ0JGIf3LKA29jQ37vy+ZVPVjIFnwZ4oTWHuTGTRzNBWIvWwzBM3Gq1xufm5uKRSCR+zDoYoZTGodNHX1rMlEkawDeTRwE5d6yGn54cWLRbajzcGVvA6/XGcczOziYgOADBLzQ1NRU/a2nwiJ/4NMCXM1I6z0rZadcHK36/P2GCzefPO2IwCoVCCQgq72jXxQDAOX41FcrIod1P+IRxIfgUwPOthLk+k0udZ4YCMBs0vx6bsNMYDABBB5BgChjGhUKEsWGd74vLy4Ag/DTAQIdkPvDzj4lqsRjVCgIMOcAM1wRDYUzQxY8uxL72XYtNjB6PpAGe3kwOHzAob6JyvV6/WqEwFpgJoeI/jAjrYAoICkCXPV07ojgsvXk3UgBqNdFs2kQu6V8moaNHOu5iE2aPqmG+p18f0+l0CSMBjHMA0c1e064oihvcu/Vuz4u5S9XVopedoMpKomvbQq7t7pYET514476wESboAOao/JC54x7gk+O2B7h+amTPvZ2dueH6OvJhttd1iurqCPPcNvLLvoH1wSOH90dHhodi6KSxURPr7toRRUeAv33CfN/Upwo/tVnyqVxOnhT7/JtKmpvJya5OSfitN9vCMAQIQBzmfY1h3bMSv1L5/z6Zq0I+TU3kysAuSdA21B95ra/+ziudkiVNDTkpXvtQQj61NeTW483EvdbvL/QPMO0nXII/udgAAAAASUVORK5CYII=" alt="Advanced Terrain Mesh Icon" width="24" height="24">

---

## Description
Generate a multi-resolution terrain mesh from input geometry with a solid base.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Geometry** | `Brep` | list | Input geometry used to generate the terrain mesh. |
| **Inner Scale** | `Number` | item | Scale factor for the high-detail inner region. Optional; default is 0.5. |
| **Outer Scale** | `Number` | item | Scale factor for the low-detail outer region. Optional; default is 1.2. |
| **Base Height** | `Number` | item | Height of the solid base below the terrain. Optional; default is 10. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Terrain Mesh** | `Mesh` | item | Generated terrain mesh. |
