# Gmsh Mesh
**Nickname:** GMSH  
**Location:** Eddy3D-Outdoor+ > Building  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAASUSURBVEhLpdZvLGtnGADwt1qlTbVW8yeYINoUiUiNLDaiiRAmQtH0z4IQZSN0uUnZnXmr5xBzEx8ak5BMP0zsg14hEWQfMJFikYbY/FnE/wj3gyWSBi33LE+z0+hBdm/ukzxfes55fn3e531Pi9A7RlxcXLjBYKhqaWnRiESiYOb1D4kApVJZYrVaf1hcXCR2dnbw2NjYy7KysgKEEId583tFWlra50aj0Tg9PY3n5ubw8vJyv81me7W1tYX39vawxWJ5kZeXl8Z87n8jPj5eolarGwcHB02jo6PYZrPhqakpfHFx8ZdcLv9jbW0NA7K/v4+3t7dNZrNZn5yc/AmzzqMQCoXirKwsXWtrq6mvrw8PDAzg4eFhDIjD4fjZ7Xbfslise4vFYnE4HB7k8PAQn5+f45WVlQ6DwaBCCAmYdSE4Uqm0oLy8/Huj0Yg7Ojpwd3c3phGr1Wq6uro6BgAhREkkkj+XlpYA9XZyenqKLy8v8eTk5HcqlSoXIeTnrR4WFvaZWq0ma2pqOpubm3FbW5sH6enp8SB2u/1XiqIoGkAIvW1vbx+y2+14fX3d28nZ2Rk+OTkxHx4ekkFBQV96gZCQkHS1Wo21Wq25urqabGxsNNGd9Pb2djqdzjcMgIqMjNxfWFjA0AkgGxsbpvX1dfLg4MAMnQgEAqUPUFxcjFUqFa6srMRVVVVEfX09AYjdbp+A4kwAsq6u7hfYXTMzMyRsYXq5oJNHQF5eHgYEOgGktrbWZDAYepxO5xUNuFwuHyA4OPh8dHSUnJ+fN62srHiXCxAfQCgUpmdnZ+Pc3FwPAp1UV1fDt/+NLv4UAFlaWvqaPieAwODhMPJ4PF8gIyMD00hJSQluamrqubm5uX4I3N7eupgAn8//Z2RkxAwIzAQGD4gPwOPx0lNTUzGNwHKtrq4uPSwOcX19fc8EIBUKxczExASenZ31Io8AmUyGU1JSPIher+9zu93uJ4BHxSG5XK6zv7+/e3x8HNPL5QNwOJz0mJgYLJVKMXTicDgczOIQzwGQcrn8dzjxgEAnj4CIiAgcGxsLu+en+/v7t8ziLpeLAjc0NJTy8/N7BLDZbBdJkq8AgeXyARBC6QKBAIeHh5s2Nzf/hoJ3d3fU7u4uNT4+ThEEQVVWVlIajcaTFRUVVE5ODpWYmEiJxWKKxWJ5EIlEsjY0NNQJCBP4lM1mmxUKRf/U1NRZV1fXhU6nO1YqlUdlZWVH5eXlRyqVCvJYrVYfaTQaT2q12iOdTgefn2RnZ7+RyWQnZrP5R4IgSC6XW/IQgMjgcrnfCoVCHBYWhumZ0IP/bwsTD89JQ0MDbGcMJ95kMnlekFlZWaRIJKp47seIy2azC/h8/ktAoqOjvYMHJDMzk6BPPI3o9XpsMBhwfn4+GRoa+jVC6CNm0afiY39/f61YLO6AwdOIXC4n6HNSVFTkea0UFhaao6KiWhFCMmaRdwmpQCD4hu4kKSmJoJdLoVB0RkZGYjabDe9+FvPB9woOh/NFSEjIi4SEBAJmEhUVRQYGBn4FfwiY935I8Hk8XmlAQEADQiiCefG5+Be1+wiRCSn7PQAAAABJRU5ErkJggg==" alt="Gmsh Mesh Icon" width="24" height="24">

---

## Description
Creates a STL mesh from geometry using the gmsh application. Useful to create healthy mesh topologies for building elements.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Brep** | `Brep` | list | Brep geometry to mesh |
| **Max Size** | `Number` | item | Maximum element size. Default value: 1.0. |
| **Min Size** | `Number` | item | Minimum element size. Default value: 0.5. |
| **Run gmsh** | `Boolean` | item | Run the gmsh process |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Mesh** | `Mesh` | item | The resulting STL mesh |
| **Log** | `Text` | item | Execution logs from gmsh |
