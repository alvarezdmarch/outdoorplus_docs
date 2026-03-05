# Read Cells
**Nickname:** Cells  
**Location:** Eddy3D-Outdoor+ > Visualization  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAShSURBVEhLrZZvTBN3GMe/v7seV6hIW/4EnbMUytCCgAtRVNyK08kiUdDrdHMgMOdgmFlAnWHx+MGW7XRBa7YF5uK4zGyyy5Y2Lo2ExBxZYkh405cmvulLkr3pmyUkvmF5Cpd017mYuCdpmsvdPZ/n3/f5HfD85gZws7S01ATQYb/5otYTFBA/fODASjKZXAWw2tjYuOrxeNLBYJCAMwD4Oji0/g79U1DPNi/Q/BKDruRBP+fEtNvtXi1gSBOgQsTjTQJSEsMyQQgWCoVW6RmCc84pkJjdZ8Z8QHkeMNXsQHw8H/xLF3h1sTe12etJvydDDwhIEuSQhLlOCXEAlMVNr9ebIkBFRcVqJBIhAGWWY7xaQLxXhnYpH/zTfPCjedDpxVYH4p+5oGkuaEUMyz09PZloyWGN379C2VA510tFAKtcQAHQVszwoE1C9H0ZfEAGv5AP/qEMrdzrSTsZ0rscmPN7PcsEox9FSRAq1e+F4HcLoe2VMFfAMGUHhEoELB6WoIVl8NMyuAUJ+P0r5ISiJKeBYm9qtwNz5Iiu60QskjO/iMd3CqER5HUJCzmA7SL0V0VMNzigE+S4DK2z0mfUVFc/JYADWGl1YJbKRT3xC0jWVlWmv3eBt0mIUwAuhvT5fOgX8qHnAAIi9Dck8Lck8Fp34cOz7Uce/TqhGrcG+xPHW/Ykqdb+LVv+OlZT9fCsE9ESd9FKjYDFr13gA05Mn5AxKwEr1Is3JczlAPwi9J0u5+2T+/cl7o6rxg9XR2OTwxHzzujlRGxCNboOti6Vl5U9Lfd40oNtB/+giF9zIE4jTI2nTD6mUV5rdEYr2YIMbWXQm+pqn9y4OBLTx1WDID+Pq8Z3o5cTN4Yj5r2ro7HPe7vnnXnSU2sUtznlpXoRCw0iFoICFssEpA7talqmbE3TJACN7xpgE4P+QVgxh7q75wfCipkN+WVCNb69NDJ/azhi7m9q+nNmZiYjJEtYwarK9JHmXakSAalaAYvUeIKsq3sNUMag94UVc2pMNW6PqUZ/WDE/OdM9b0G+GuxPDL+tmFf7uh+11NU+OdGyJ3k64DNIJ5YYJ13g1BMq1z80QBfFDHpvWDG/GVMNCzJ5cST2UVgxe9uPPNIG+xOUSXQ4YlJP7k+oxqmAz7DEaIfkADYy6N1hxYyOqUY25M64ahDEyoQaT9NFECXgM0iM/wbJAbgY9K6wYk6OqYYdkt2T60MRkzIhCOnEUrwdkgOQGfR3wop5nUpjg5wLKyZlQpBrQxHTavzRSp+RvVayITkAAYjv2L7dHB0ZidkhNF1Wub4YimTKdfndkw/2bpB/zF4rFuSME1E7gKyDAfES98bfTnV2JrIh2dN1vqtrqb2hPt4qQTsmgWfvrtMytG1CZn1H7M4toxPoigOYe8W39f75vt77BLGmq6NlXyJQIM/ul8CttWJB6MSTkNmi/32KrVsFA6J5DAvN9fXx3fU7lqq8RT/ViuCk+N0iuAWpc0AvYLgHoNHu5Hks5AB0N8P0ywy8SgQnxe8UwYMiohsYHvxfHwA9eQzmZgatmGG2iCEuAFfsD72ouckpW6tzhf3ms+xvA2Meyis2RgEAAAAASUVORK5CYII=" alt="Read Cells Icon" width="24" height="24">

---

## Description
Read cell connectivity and cell zones for a region.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | UMCF case containing the region data. |
| **Region** | `Text` | item | Region name to read. |
| **Chunk Size** | `Integer` | item | Chunk size for reading owner/neighbour files. Optional; default is 500. |
| **Chunk Offset** | `Integer` | item | Chunk offset for reading owner/neighbour files. Optional; default is 0. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Cells by Face Indices** | `Generic Data` | tree | Tree of cells containing face indices. |
| **Cell Zone Names** | `Text` | list | Cell zone names. |
| **Cell Zone Indices** | `Generic Data` | tree | Indices for each cell zone. |
