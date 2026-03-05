# Deconstruct Case
**Nickname:** DeCase  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAUQSURBVEhLY2AgHggwsLImMDCxFIDZVAVsbAGM3LwdzLz8DYxsbAsYWVknMDAxJaArIxmwcvEbMAsKN7BKyzYwi0o2gNggixg5uRsY2dkbGJmZJzAwMDig6yMMREUlWMQkC1iV1Sawq2o3sCoqwy1h5OZZAPYJJ3cDBzf3THZOzoUMjIwNDAwMCujGYAWs4lIJHFr6E7gt7Rs4jc0b2LUNG1AsERHr4BEWXSYkLHxRRFT0iYiIyBNBQcHT7OzsKxkYGDJwxg+zuLQDh6HZBH7/yAZed/8Gbnv3BnRLeKTllgmIiDwVERN7AsYgCxCWXGBmZZ3CwMgICrYIdPMdOPRNN/CHxHbwhyc2wCzhMLSYwCQkeoBXU2emkKT0DRFx8SfC4uLPFJWVnwUGB7+NiY395uPr+1FEVHwPIyt7FyMzayMDI2MHAwPDCvS4cRAtrG3g9QiYwW1pvwBmiaCu0RpeG6c2FjGJHYIKivtFJCSe+AcGfo6Ni/smLSPzUVNL642RsfFzc0vLJ0bGJhdZ2DmXMzIzz4DGCaoF4pWdDSBLhNNLG7gtHRdwWznOELBynCOorrWHQ9tgJpui2gJHP/8jjk5O39Q1Nd8ampg8N7e2fmJuZf1ETln5Aic//1ZGTs42SOpixWJB8+QGZEsEQuI7OE2sFnBZO03kdvZu4dA1mgHyiZKm1k1LW9snkTExb4tLSj56+freEJRXmgxKwrDUBbIEwwLJ3rkN6JYIxmc38Dj7TOAzsVpg7OB4WdDBrY2JX+B4UFz8iYjIyK/FZWVvZ8ye/XTmvHn3MvILN4koKLXBLMGwQHr6ygZclhi5eh6zsLF9E56QcI9NRPw4yCdpxWWH5i1e8mThkqVPWrq6L/hFRG0SVlLug/kEwwLZhVsbsFmiGJ083crR8V1kTOyn1MzMT7qm5s94NHS2s8kprqjt6t2fXlq6l1VRpYtVXrkROcdjWCC/9mADNkss3TzuhUdH/0jNyv5kZGX9PCg07MvMRUtuCRuZbWPiEzy/aOOm/au27dzvHps4GTnHY1iguP1sA7olJgHBZ3IKi76m5eR+MLa2fV7d2PR+0dKl3+cvXvJp6dp1993Sc2azSsntWLNzz/6jZ85eNXDzmgKzBMMC5cM3G2CWaNa0z3MICPpUWlX11T8s/F1WUfH7yrq6T4lp6Z96Jkz4uu/I0dd3Hj95evvxk3s6nn7L2FQ0F7CraC5n1zJohhUrGBaonn3aALLELintQmVt3fe80rIveSVln8pqaz85e3q+T8nM+rhg2fL3uw8een/n6bOnmw4fOx1aXr2c296tE5SEQfmEQ8dwApuK5gyQJRgWSE9ctEJx29kJtTsP7l6yYuXXpvb27zbOLh9D4xPeNXd3f1q3bfv7E5cuP5+9btMl0+zSOaB8wh+S0Iit7GJTVFmAbgEDt7m9g1TP7I71j18fufz4yYs9x0+9Wblp67t1O3a923XqzOO5+44ct6xtn8Pj5L0UOQkjl10gS9hVtSYw8fFhFHYwIMDr7p9gP2f1zPX3nx+5/ub9g979x/Zqd8+cItE1qw0U8Xx+4QvQ8wnIEi4b1wlsskpEV6cK/GGJBTLTV/bLrdrbipy6+EPiFiDnE4Ho9A5OfdMGBmFhDXRDCAIWaXkLkAuRk7BgZMoCWD7hcfaawCwtT0aViQbY1DQDRCs6JoAsEUzMWSBS0tjBrm9KeaWPBgS4rJwS2DX1ia9/gQAAiPElzPSguCcAAAAASUVORK5CYII=" alt="Deconstruct Case Icon" width="24" height="24">

---

## Description
Deconstruct a case instance and expose its regions and file containers.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | Case to deconstruct. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Name** | `Text` | item | Case name. |
| **Air Region** | `Generic Data` | item | Air region in the case. |
| **Vegetation Regions** | `Generic Data` | list | Vegetation regions in the case. |
| **Solid Regions** | `Generic Data` | list | Solid regions in the case. |
| **Initial Condition Dictionaries** | `Generic Data` | list | Initial condition dictionaries stored as file containers. |
| **Dictionaries** | `Generic Data` | list | OpenFOAM dictionaries stored as file containers. |
| **Lists** | `Generic Data` | list | OpenFOAM lists stored as file containers. |
| **Scripts** | `Generic Data` | list | Scripts stored as file containers. |
| **Meshes** | `Generic Data` | list | Meshes stored as mesh containers. |
| **Text** | `Generic Data` | list | Files that do not meet other categories. |
| **Patch Names** | `Text` | list | Patch names found in the initial conditions. |
