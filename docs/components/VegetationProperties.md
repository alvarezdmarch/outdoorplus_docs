# Vegetation Properties
**Nickname:** VegProperties  
**Location:** Eddy3D-Outdoor+ > Vegetation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAANySURBVEhLpZRfTFt1FMc/imVdh9p2o2vLH6GdRVaBFSgMBtp2YYNNZBM2IU7R6NAZSSQkjjiNv8UsNtnD6qIZxofdF6UmS2iyB3nQeH2qDyY8+NDH+8hjH32sOchvdrftMuQkJ/fh3t/5/L7fc86Fx4824O5OqhqZsB96nHC7GliJj5OLHifva8HqHiHvqGcLuFVW/Led567i3JFech/dJnPrd1QshQmUdpE1gcfcftYmrmBcv4+68TPq5q+oniRmqIvNS59izH+G8c4XGLNLZL1+CsDmjn1ik06x9aFwO5zc6R0nt/QD6upPqGvrKA3pfmlvClR7nNzsl6Tf/x61eBdlh0RHMQ82YYkSsav3JGZ8DHPgFKa/FSvQhhVLkAeK9qYn2vvZmLuJevNr1LvfoqpBjp74/woSU9dRsfMYI/Os1oJ0DmN6g1iiROwqV9LYguX2sTU4gTl8Zvsi6w8pOPs5SiATn5AemME4s0TGDokM7kHB2FWUhkx/hRpbJDP0Osbsjf96EhnA9PixRInY1drJZqSfvCg51ITV2Iyle1KhILmMskNESTRFbmQOQyDhOOY+F0VPAMsbwHIeoChNl9zfQHH/0xTFKllG2B7dtx8ATiyiyiGj75HpW+grTX43WQonG63hOYzDYTYFIErELq1ET5eo0D2pUDB4BaUhox+SPhQiP3d/rrTw50JJnqLE00xBAG4fllillRwM/qtGVGirKhTELqM0pLmfnC6us2MyVGzteXSTBaSnq0JB1zxKQ0IpX6G8uGRCJUqvXiMtjS+frpGLZO0bL7+V8ttvAzreQAkkECcrvtsBoqjrNFlpvH1PLmdIn17AKIdUAMIXUAJxeqi4vc5gFLPvPEatjX9tmdULK6wKpALgPko2eJKM5wVy9sI6ozMthZ4pDBnhWhCxK3mJrB3gfqKOO888T+7wMKvVLJKMnG22XnwFQ+9JNUhsnI36faxV+1VLHHuqgTXHsxQiU+Gt6R+nHxSXHoRTvkLnBEb5MmqILKM3yAYwbi9aLc65/OQOBMgPLQ+Vet7q/tsbwuy+SCZyCqN845MfkGkM8QfwMeC0F3pUuJ+sZ6WhiY2OGdJ6hI+kMPQyBqL8UlfPN4Dffng30eZwkfH3kRVI+8sYzx3nnsPFPbHU/vFeIuH0sF7n5C+x0P6yVvwDReoYfj49jkcAAAAASUVORK5CYII=" alt="Vegetation Properties Icon" width="24" height="24">

---

## Description
Define vegetation property coefficients for canopy modeling.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **a1 (Stomatal)** | `Number` | item | Stomatal resistance coefficient a1. |
| **a2 (Stomatal)** | `Number` | item | Stomatal resistance coefficient a2. |
| **a3 (Stomatal)** | `Number` | item | Stomatal resistance coefficient a3. |
| **D0 (Stomatal)** | `Number` | item | Stomatal resistance coefficient D0. |
| **C (Proportionality)** | `Number` | item | Proportionality factor. |
| **betaP (Turbulence Production)** | `Number` | item | Turbulent production coefficient. |
| **betaD (Turbulence Destruction)** | `Number` | item | Turbulent destruction coefficient. |
| **Canopy Height** | `Number` | item | Canopy height (H). |
| **Radiation Extinction (kc)** | `Number` | item | Radiation extinction coefficient (kc). |
| **Leaf Length (l)** | `Number` | item | Characteristic leaf length (l). |
| **Stomatal Resistance Min** | `Number` | item | Minimum stomatal resistance (rsMin). |
| **Global Radiation (Rg0)** | `Number` | item | Global radiation at canopy top (Rg0). |
| **Long-Wave Radiation (Rl0)** | `Number` | item | Long-wave radiation at canopy top (Rl0). |
| **Evaporation Sides** | `Integer` | item | Number of evaporation sides. |
| **Min Cell Size Factor** | `Number` | item | Minimum cell size factor. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Vegetation Properties** | `Generic Data` | item | Vegetation properties as a Setting instance. |
