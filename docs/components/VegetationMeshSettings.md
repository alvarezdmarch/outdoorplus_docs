# Vegetation Mesh Settings
**Nickname:** VegMesh  
**Location:** Eddy3D-Outdoor+ > Vegetation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARrSURBVEhLpZVLTBtXFIZ/NSQQKPEDOyAejh/BGIOpAYNNQrGd8rAJD1NAxSVVnAeOqEpLSiqQUKUblbSWiJRJFaqJumAWbeVIjWIpi86mgqy8aCUvWbDwkuUsZznVsT2pMVAq5ZdG1njmnu+c88+5F/j/0gJ4YjQadwBESh++k5o9mLuzAW4kdE3OZDIKAMXtdis6nU5yOp0E3AbACuBAYRn9UlInS98A38gtJDb/BLu9AV6r1SrnqyERwOTAntOHv86cwT5BCBYIBBR6h+CMMUrkVWlMVWbvBNa+fI7Ew9dgj/4Aa27XZ2nxVhrM2oEMQYIzEO9uQNBdhEDt0+vz75jNZmV5eZkAVNkhaa09iM2sg7v/K9jqC7D1V2BjX0Cghd4wxCdvwL5LIaEx4CAWi+WypYAtDousNWAfQKzQKgKo7QJqGhHx3wJ3Zwvs3s9gS9tgBFn8CYm6Rp1UUQXJ7kHa1avfIxhdlCVB6kzIvtgHe5kFm/8GzzRGbJQCAu0jSE6sI/HZU7BiSLPdIlMQypKCXm7TZ3vDEL1jEOm+zYe06smzN0h8/xLc8BzEI4DJh2B9N8D3zkAohlwuAMorIfkmkVI9Mbcj09ZhlciToXmkKIHKC5BWtsDfe5Tz5DDg+rdgBJn+AYwgwbvgCTK1Bq51ACL1mlqlGm8wamRqGXkSXYUQ+RzJs+WQ7Q6LfG32mAqGVsGKIdSuvk8gjD8AR5V0hpCqMWrkah0ORhchUMaeMMSPv4ZAEKpkcRM8mV8ITtfbgQwEV8BKIdFNsNB9cP1RCAQJL4EvOwtZNXnwJpKuAex2+LHb6kXa2IjsUNhzQNXu7OwQgIYwD7i6BHYShDy5EoXQ2g/R1oPd7e3t3CCpg+V0WaXRqd5sTQOyTh/SZDxBCtOdB3gXwYohXbPgP4yDK4ZUG5CttSFjaMJeux+iOieq8TTxarsK8/BWgc4FMBXiW0DCNmyRW8askncOPH3CDj9SARZQ3PMOiSpxDkBc+BGJkyBHAK6bYASxh8FrTUhHX0eV8efjiivqUqwDxqxrQrcb/zuuDD8ezl2dnzbtdYWQ8lxH6jjIEUDLPJhtFFzPkkeu765XKFuCxHZiSt9Kn+IYRNId65ApOIG64905kGNQm1ngkBiJQyiGHAHYZsGMHeW7FJCCW/wQLjSdy07/Np2rxOJDigD2cXvuOf1HIO+iW1K3lcgK+Nk18AQ5AtA4kayoQ5oWU2amfgjkSUMXUtaBCvFiC3JwetY9BcHk1eypLSzeu6hdwRtIlgJwToNITQ+42ivgdQ6kVE9U4xs9eZMJ8MEkBPq6XCEk/bfzE69Crs7ilypNbrOrOwQoSFvZhFjjR+DIk1KIpR9Jkxep4+ZkMA5ekz8XfKVBj5NZ1wZmiyBRDLEFIZQO49BXeFxrw++FbaGiNNB/qqwavtpucCqEjFeHMbiMjUu9SL5Xhgennr2nqaoec5f84FTjLf0Qyt8HR5WWvvsu0lbUYO28Idfnf4/CU/QPSuYn/3qplJAAAAAASUVORK5CYII=" alt="Vegetation Mesh Settings Icon" width="24" height="24">

---

## Description
Configure mesh refinement for vegetation regions.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Feature Refinement** | `Integer` | item | Feature refinement level. Optional; default is 3. |
| **Minimum Surface Refinement** | `Integer` | item | Minimum refinement on surfaces. Optional; default is 3. |
| **Maximum Surface Refinement** | `Integer` | item | Maximum refinement on surfaces. Optional; default is 3. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Vegetation Mesh Settings** | `Generic Data` | item | Mesh refinement settings for vegetation regions. |
