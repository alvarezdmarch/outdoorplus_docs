# UMCF Case
**Nickname:** UMCFCase  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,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" alt="UMCF Case Icon" width="24" height="24">

---

## Description
Create, read, and manage an OutdoorPlus (UMCF) case.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Read Case** | `Boolean` | item | Read an existing case from the working directory. |
| **Write Case** | `Boolean` | item | Write the case files to the working directory. |
| **Clear Case** | `Boolean` | item | Delete all files for this case in the working directory. |
| **Case Name** | `Text` | item | Case folder name (no spaces). |
| **Working Directory** | `Text` | item | Folder for case files and results. |
| **Air Region** | `Generic Data` | item | Air region for this case. |
| **Vegetation Region** | `Generic Data` | item | Vegetation region for this case. |
| **Building Region** | `Generic Data` | item | Building region of this case |
| **Terrain Region** | `Generic Data` | item | Terrain region for this simulation (optional). |
| **Domain Parameters** | `Number` | list | Domain and refinement box parameters. |
| **Timing Settings** | `Generic Data` | item | Case timing settings. |
| **Simulation Settings** | `Generic Data` | item | Simulation control settings. |
| **Simulation Mesh Settings** | `Generic Data` | item | Simulation mesh settings. |
| **View Factor Settings** | `Generic Data` | item | View factor settings. |
| **Custom Entries** | `Generic Data` | list | Optional additional entries to merge into the case. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Logs** | `Text` | item | Case modification logs. |
| **Case** | `Generic Data` | item | UMCF case instance. |
| **Domain Box** | `Box` | item | Resolved simulation domain box. |
| **Refinement Box** | `Box` | item | Refinement box derived from the case. |
| **Total Mesh** | `Mesh` | item | Total mesh for the case. |
| **Building** | `Mesh` | item | Building mesh. |
