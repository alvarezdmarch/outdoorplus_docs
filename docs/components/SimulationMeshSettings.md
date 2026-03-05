# Simulation Mesh Settings
**Nickname:** SimMesh  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAATTSURBVEhLrdV/TBtlGAfw93p3vZZbbQuULSm6MkahlJ/ya+BYuyYd4PjlnDCdhFaZ7Icb3ZBNGWYvW+huc0BxTKpYuUWXMR1bhy4WHRZZsOrYiGsUh26d0YQ/+2f/xDyMM6UMZ9QnuTRNe+/nfZ/nvjmE/nkpEELdKpXKixCqjvzxP9VqUlu9g23nSkyloampqTmE0FxWVtacUqkMpqamAjiAEMILsHHhNviETS1fRXRe1rNMLf5Q/jnexx51KhSKOSkhCwKgJnXT2eKKsShCGQAEMKPROAf/ARxjDBu5HLnmfBlQ6qrNlMFmjzrsuCA7j8/JLuPUGH1AHf140CX34UQyYwqQInGt5yWZyxlPZfLQvujo6AAAGo1mzmazAQAnW1zFolTL68wLjk/ZbnyZ7cNDsgH8CtPAw41lzFb3gNyLT8rcnFwUO2uxWOZ3CwsmrdGF5CL1NELIstAqAIR2IZRJqo276fWOL6WH8Ij0CL7KHseA9LMdXHy0OhhFRAU30mZPVlzeNGBwwS4BiSU1gZ6YWdwZE8R1Kz5yrCL1XCRgfJ7Suz9mtnNeaRMOR5ITtCFYBHYJi0KrDPQmzwa6zAPf9fQ6nzCTI4pJ7k2FnyuQWD1LAB9Ti+30Rudr1AY+HElOSJoHWEIaDJ+JVqSbSkvMmJ/JJsmLbtiAlHgsWMue5GtWdMNMFgM3mCoMyARTjwE5Kq5wAtItsTpKqVwP9Hpt9JrZPvYUB4hKoQplkLk+mMke9rizWrpnkCaYkHZNSmidePvSE9ykS3A4Au06QJn4N9iqD+qVZncxk35dpYgNKQn5bCNTz8OONzNVbqt0L98lG+TgJLvYU065KG52YXG4/gqk8QfagMORLrbUWaPIHTGps/3PFZb/alI++e3WKMOwGFEh4VEsp8vd+XTRWD69YSyNzPOpRPEBc0HZLJzW6/UCACF8APjpAgzIoKS4q1KefN2kTJpsXP/M7dZtO++UJRX5K3VG/25FxWAxmT42MDAwHyQhWGmJ6cGKwupAnEgd0NMFPhg8IAvpfgBMk5lYQHol+X1b4vTjLxc97T+8pcHfUdd8+7TG6vpE+qrdSpkGc0RJvk10gUfIiTB4SDzMBNq1KAPw5Q6ZjAXEJzV0NGabvu9pap3hdh6cGWztvjXc1jdxUXfgzH5xCR+ek+WQJcBdcjUWEC7ZcOnd1mN391Zuu3uls3/6u7PD/q9q7OeuMQ1HYfCRYXwYsgQIECsxIO/nmIf6W/G9082HA0NdzsC468L0LxdHb/3m8oxey29+JzInyyFLgN8JOT5va5kccbrunznUdr9rX8u9ke73fpw65vzCa9rlukqbuQmmpr2FKuS/Zhrxo5AlwDBBO/7oOPGZt9f505D9rZ/dO/aPXnlifd84mW2/SRe3C4/wISqXh5z8HQJhjATQUwgZewj6xMza9M5xTUbvDSLeHj54ISetVCYvhPFhyEFJvSNblLJt0eJhpahAtOUSwXLCTCKRNkrPhydeQHokdY4qKt/2yLfYQmmsSGr7hojlIpE2UsuHJ/4Ss5WzkjlYi2JSIhd5ZK1G1LomQrboJEfIBF5o134yzZFDrlzc639TaUhc/TahcgDSTsTzZ0kdZxap4M31v5aiBMkseQQLj6Am8sfl6k8UT3QT0LgPJwAAAABJRU5ErkJggg==" alt="Simulation Mesh Settings Icon" width="24" height="24">

---

## Description
Configure snappyHexMesh settings for the simulation.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Add Layers** | `Boolean` | item | Enable prism layers. Optional; default is true. |
| **Box Refinement Level** | `Integer` | item | Refinement level inside the refinement box. Optional; default is 2. |
| **Min Refinement Cells** | `Integer` | item | Minimum refinement of cells. Optional; default is 0. |
| **Max Load Unbalance** | `Number` | item | Maximum load unbalance. Optional; default is 0.10. |
| **Cells Between Levels** | `Integer` | item | Number of cells between refinement levels. Optional; default is 2. |
| **Resolve Feature Angle** | `Number` | item | Feature angle for edge detection (deg). Optional; default is 10. |
| **Snap Tolerance** | `Number` | item | Snap tolerance. Optional; default is 1.0. |
| **Snap Solver Iterations** | `Integer` | item | Solver iterations for snapping. Optional; default is 80. |
| **Snap Relax Iterations** | `Integer` | item | Relaxation iterations for snapping. Optional; default is 8. |
| **Snap Feature Iterations** | `Integer` | item | Feature snap iterations. Optional; default is 20. |
| **Included Angle** | `Number` | item | Identify a feature when face angle < includedAngle (deg). Optional; default is 90. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Simulation Mesh Settings** | `Generic Data` | item | Simulation mesh settings for snappyHexMesh. |
