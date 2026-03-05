# Soil Material
**Nickname:** Soil  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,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" alt="Soil Material Icon" width="24" height="24">

---

## Description
Define soil material properties for terrain layers.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Density (rho)** | `Number` | item | Material density (rho) [kg/m³]. |
| **Heat Capacity (cap)** | `Number` | item | Specific heat capacity (cap) [J/kgK]. |
| **Thermal Conductivity 1 (lambda1)** | `Number` | item | First coefficient of thermal conductivity (lambda1) [W/mK]. Used in the formula: lambda = lambda1 + lambda2 * ws (where ws is moisture content). |
| **Thermal Conductivity 2 (lambda2)** | `Number` | item | Second coefficient of thermal conductivity (lambda2) [W/mK]. Used in the formula: lambda = lambda1 + lambda2 * ws (where ws is moisture content). |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Soil Material Settings** | `Generic Data` | item | Soil material settings for terrain layers. |
