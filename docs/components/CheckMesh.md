# CheckMesh
**Nickname:** CheckMesh  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAQ9SURBVEhLpZVfaFtVHMfPL+femya3+d90zlvTdG0pZdmWNm3qaplp67J2Ra1uw8GEVkd1Mot1Fq2bYwcn5UofekXGwsrILSotbKPRPTQyJJXhiuzhKiJ5GHKRPeQxj3mM/K7eklzSVt335eZcLt/POb/f75tDyH/TeJCGVgghk5b34V3WuyraCNLK646L6nXfb+wt8VoqxEVUQkiCEDLj8/mK+I357T9r6yZqyusAhzzIJ7PLnnvspuc+W/I9ZAi55nvEJNqZn5ycLBeLxXIsFjNM8YlrfL8bZKaHO5S9LiryiusW+8Zzl1VCzolKCk1QaBiNRsvhcNj4jdoJkAhBMLdQN618K37J7riW2C3XV6wSMi3Op3q7+kpoZpp7vd6ypmmG+czMTE3zcADE9AUhqX7vuMTWxavsrrjArBDFlZbjXXHDHHVsaLTkAHfRNE+n02UOHPmKnvwtCVwrKf5FJec4z35wfMBOcc9mgt6G0sW6N1IImXfOKUFvsCT5m4q6rleWwTA1zVtonzbhWkkFaKteBThL97MbfFKZ5QbUC9ygOjKUNHYZ7+otvSucVNv8LQU0RlM0wqcTxGKleQMN66+Jn6uXvb/IB4VXNqoAU7SD/Ww/wX6yn2GnuUhmfHzcqG9lA80ymOZmk9E8aGvSP3R/reB0fRF4zA4JL1UD3qat7CE/tgWZ519I9XX1bDUSTRKJxBbE3Pna2lq5jUY06wh3CWPVgHdoM9P44W0hqMXFxXKTf28xl8sZa4S1+lsL1hFGSLcwagGAxH7ln6sJafdJBcZYWQK/Pi28rD5tC+i4bvPvK2yXk24hWQ04D3vY7zS2BVmgPalz3IFVhNy2n5aP2zqzOF1vcoOrOMJJLp5dEq/KtXKCkJgwXA2YhgDL0/1bkKO2xg2seT0RihLU6xK49V5baDNik7RRLppddszKtXJiQnr5wWrAe+Bhj2irAblHD8qNwBc+oR2qi/DFj7mY+hHXp0rg0gVCSyNDR0tXhFOp7cKIkDh/pBrwPojsD5AMyDFwb5yAhuw0bV59Bpw6nqQNPHmEYE7wNFiunRIf5/utADv7EwJsFjyrmIE9hCuchEB2AqRMFLxaE4j6GVtHxjyJmfjtIH384WrABKHyYxDZA/DKR0DY7IY6Dcs1AO5NPMk6PyC3gyt/wBbQmqBev28/y3aCHKbxagDeVt0E1r8Dp4InmQIx0wn2fAh43Wz8Mu1VGsBewFTf4EeUWpC045IcsbXnav2bGnITMvcq4TIPwC8fB8fG6NBwKUR4PQSC3g+ezSi4tbGO7vxNflDBEa6E4HTVk7o5vKisvlaFnyKgTIEzcweCijldeJLLtE21hhEb7wPn2v+5ixMRwqmfgU81IVdoSDXDmOb7lRZwYTnwbn4iTcahLvcjbZY/hb0q5uR5CGTxWrV++CTyuoltDhvvIlT+N3VG/QUqZqweA3fWiwAAAABJRU5ErkJggg==" alt="CheckMesh Icon" width="24" height="24">

---

## Description
Run the OpenFOAM checkMesh command for a case region.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Run** | `Boolean` | item | Run the checkMesh command. |
| **Case** | `Generic Data` | item | UMCF case instance to check. |
| **Region** | `Text` | item | Region name to check. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **CheckMesh Logs** | `Text` | item | Log output from the checkMesh command. |
