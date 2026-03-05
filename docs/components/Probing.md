# Probing
**Nickname:** Probing  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAS9SURBVEhLpdV9TBNnGADwK9ezQu3AOcVkZmoWGVMzdIxtGXOwZIQlwtS4xI+JVDczXUxgBDbiJPcyo9zAwlmrfPWg5WNgRSh1BKpDRVQsTqw2sxV3HMfBa9M1OOUj/rk9mi5wxajxSd7mkrbvL8/zvPe8BPH8EfEulaxNCE3LhGf5ly8Vi8mo9bvU+Uz53BuodK4bfT3HwMZQqVr57144PqLiVm1UbUK14e2oOvw84sJ7UAA5OldAG8Jo9k0yPlH+v2dGArF84VplQuahsJ/YE5oGVK9peSpCR/zBJIfmIIIglsj3mTHWhCzX5qq2sqfVJahFXYpOaarRs5Aj8+6hjFc62DhV2u6n9ieGfD3xO+pj9mzoj8geSqM2dQGaihxX65mfkwvaj+2tvJo3x8DOhOjm3Udpc+rYZVTSZvn+iVuUK6wW1VfM+dAMJEdyo/eezNmeNfjQ84B/4HnIV+lM3r1x++yFGuv/jQ8geREu5vOw/EbYcxrQo9qEDlGflmUrPzEFkIxZKaaqHEPfmMfPi728UK3jvMV0sW+wVxQeeMb43yrOeLYuzGgOIFvUB007NVwZZBIEXFOtQ4BcVqWjzcp3rCXbcntu2q+KVu4EvmA5I1k5C3bar4tOe5/YwjXjTss5qZmz4oFeSdDnVLq+WLCrbWomQcB1KhnZqCSm5LNv2lma8Q32uMQR511s5RoxIAAM9d4VIJMWrgkD0sy14CHnML5m75O4YpO3SGvsPhjRyQASBKQrFlnPm5sGJt0SP+Ee5gFBWfv8fpcoDjvv4n9ue4USusgHa/T238KQU8SeSx6JzqL90JP7/eP8/f4Jvr3uwkBq5J62qUCiXq9vG3E4BZuxBj9ZdXjY4RIm3CN8q7EBtxob8YmyWt+w8y887ORxY3mdr5g+7Dtn+V2CxkNPoFxNXCtu4mx4tH+Shz1jY2PjCfioqKjowo7rgs1oxk9WzWPgVscl0Wb8Fd/quCICAj05XX/KDyWDcrVwJzH0xGm/IUK5AghkAntOy2LPq2+0XTQ3DDxyC/yI46agpw/5YEG5IBNATLpSb0WRwS/19gtwsgCBkwUrcITP1HYObFiwfVqJHgM8uRh1kUuZ6m17uo/SB3yP3IP8pHuIN+uOeVm6wHer47I47sY8NL7L0iGhrP1+OF0AjXlG+WJa5yvc+EunXlPOwBsfBAiKSATIHfItdCryveP12XRfjc7g7bbYJFfHRdFmrMeS40/hUutZH5RLctwRAqcL3hUmLJudOlaCAEkRjqYibjIGFS5bc/JcWY0HMoGe6OkCX1HegVHIZNx9j28sNPYfXLizSj5WAAkCbAqKnQk5S65i0Opku1ln8MIRHnHewXm7s3BBnLZ1prECSKn6MCMHiHiCSDQoKGYmxEV9gGrIGLZyW2Z3fkq6w0qlMPDGd6m+RXLkh9np7OqQ6KBhF4iIVILSNivUzEzITSoB7VeuME0dKwHkyOw0dp3y/ee+TpfsIEIzryheY+TIfjLKBGMlgDSrvmR2kLEoipgXLd/kmbGYUH6YodBMy4Qml5ogE0C+J1eysWTki1+Z8lhJzFqvV8xnAclXLDKZybeZpJD5L3/pyyIimdBo4xTq579//4t/AV4OQGldaYNkAAAAAElFTkSuQmCC" alt="Probing Icon" width="24" height="24">

---

## Description
Define probe points and run probing for a UMCF case.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | Case to probe. |
| **Probe Name** | `Text` | item | Name for this probe set. |
| **Interpolation Scheme** | `Integer` | item | Interpolation scheme index: 0=cell, 1=cellPoint, 2=cellPointFace, 3=pointMVC, 4=cellPatchConstrained. |
| **Region** | `Text` | item | Region to probe (default: air). |
| **Fields** | `Text` | list | Field names to probe (e.g., T, U, p, k, epsilon, nut, p_rgh, rho, w). |
| **Probe Points** | `Point` | list | Points to probe in the simulation domain. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Probed Case** | `Generic Data` | item | Case with probe definitions. Use GetProbes to read results. |
