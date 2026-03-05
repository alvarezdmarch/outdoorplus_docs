# ViewFactors
**Nickname:** ViewFactors  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAViSURBVEhLpZV7TFNnGMa/cs7paXt646IL0zCXBYxBsWK5KIg2CEVkmE2UToz3+xzb3HTqkPecnqIdl4oMi3KXYYNyGXdQGANHGE7niJl4GXNb5vjHzIQsahBjl+8cQVtZ5rLnnzZtz/vL8z3P+xWhlxdhkKYkxslSTb7IV/H0MxIhJHH73X9XOBkbul3BHijQXGSzNf38TmVJegS9NgYhFOjv73/Z09Mz0P2Zl9I8NO+1DfTWXfkqh6Vc2wWl2l44qbnE2r1ugM3zJhdFb8wqKSm9n5GRMazX64sQQoz7jEk1BU1RJlMJa2xylj+rrgSHuh4q1K2AIZ9rOvlC7QDYvQZhO1Nor6xwjDqdTuedO3ecJpPpmk6ne8d93vOSLCeCjWbpBmhU5kK9Mh9qlOVQpXaAQ10nQMo0HWyxth8wZAeTX1B1+uwjDHjy5Al+cRqNxlb3oYIMaMbcA6RxX5t8D9euSIdWxWFoVNqgXmmHGmUxnH0KOamq5sXj6oOdzGcnqqtqHg0ODjp7e3sFQKIh5ZZetnGxS/hKhKbkUzFHO+hNXJcsFToV+6BdkTYp5AtVLVuhbodybSccVBbbjIsT7vX09AjDsVZFbxk6qB06EkAui5gAMAhNraMSrOdpk7mFXmfpoN9jRci4k2yoU56AGmUplKiKeOykUt0sZLJefqA0flby9+mfmEcePnzoNC3dfNvmcw8CyRULXQD1VLS1X7oa+mRroYVezzfRW3lXiOikmilhx48rijK25arOHD6u6TK/rzmevzw0aSgicOnveV7DLwKaqUXW76SJ0C9Ngl7ZBviK3so20NssjfIPzRjSrLAKkNOMjcdODikO5hUxp3i76oylWHOOw5kUai/DHmX5sXyvIdCR8a6AFiLUekW6FETIagHSLdsBbfRurlaeammSp3EY0sBksbXMMTaBjKmvUBWbx9uFj6tYgFyBE16DLwLOEUHWATIKrkhjn4OsgwuybYCDb5B/wFfL91oK6NTMeHJRoxh86USFKzFE3fkUMgA6MtYV0EHMsv5IhsJVMnISyJYJyDFiU3YuvTvnWbtKQVxG7AS3q1uA6EiDK+BryevWG2QQYMgAuWQC8i21ku2k15hxhbOot/PWkGHV5xVpUCMHcy2TybnvidiubtC7A3ok0623PALgBjlbgPxARLAXqWium4o3YyfF1DJbFhWX30Rv5zsVH0+0y8HwFrHCIqRKXSNA9OQiV0CvxMc65DEDMOQaMYftI3S8eFxxghOeCD/ZRpssuMLPllFs15dMFutgjprF4xKd6MkFroA+xFh/lrzCXpVM469L/NnBieOKgrck01ubqJgj2Ek7ncyPBy9CWGhVWIRlPMPkcg6mwIwhLgB8VTQjKvsnpDL/6jEVbnv4wSHvgOrUVwNbSyQBef1EpBlnclmaAJ3UCh4HjyuMIecV+5+7VrKF4IuYnIwgMihyAoCVgFBwHiL3Vko19lUhC39pqKkd/aa7Zyz4jYA/c9VzSsTg46CLiuP7pSZhT1ydYIgF0mSbP11MzF8y2T+dNiQkpMLCcfdGR0edY2NjzrKyMufjx4+d9pyj95PnhF+ro0KyLlBL+Mn2xE6v45KIBUkIIbn7YEF+fn6pycnJv929e1e4FTFgeHhYeD8yMuLctX7jSMrUmd29xEJ+PHjspIFeyb9LhW/xR9Onuc+cTN5hYWGnOI7748GDBwLElpn51+qg4OsNhF8ODr6P0PM4+EtUNJvuofvIgKbNdR/yr/Lx8fGPjIxsMRgM3b6+vvMTkTwsD3nvvynxZ/uJ2Xyhx8y0lYRvLELIw/3Z/yNyLVK9uQlpU7wRUrl/+U/6Gwy8xlxBW6MkAAAAAElFTkSuQmCC" alt="ViewFactors Icon" width="24" height="24">

---

## Description
Configure the view-factor discretization for radiation modeling.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Domain Sides Coarse Faces** | `Integer` | item | Number of faces in the coarsest level for domain side walls. |
| **Domain Top Coarse Faces** | `Integer` | item | Number of faces in the coarsest level for the domain top. |
| **Terrain Coarse Faces** | `Integer` | item | Number of faces in the coarsest level for terrain. |
| **Building Coarse Faces** | `Integer` | item | Number of faces in the coarsest level for buildings. |
| **Vegetation Coarse Faces** | `Integer` | item | Number of faces in the coarsest level for vegetation. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **View Factor Settings** | `Generic Data` | item | View-factor settings. |
