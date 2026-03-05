# Box Domain
**Nickname:** BoxDomain  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAALuSURBVEhL3ZTbS1RBHMfPnPvZs+u6lBFUJl5atAUvBEUmiemWWnl5WEgLLyi14bLLIrVG4qxJDGHsgJFHTByRaKPEpSCNiH0wMojYhx58iB76T2KSgbNjukv0EH3hwDlzZn6f+f5+Mz9B+MfUeFjydfKDf0MlbXpvrMu4mWzRB1MN2jVUrbTV8JP+RIVe0XtjyLhOsGsZLbo3YMy5hGc9W7BJH071uZ700zn8onzVj4wRhBy38AvXMnzmWoHL7jUYMu9b854vkELihR+RT/GvhzzpC/zivdQYVZtjYbWVrJn34GszAVddc5BBJpwJTJ0wyMy+HzBc8AZXa13JeiN0iotVwn0LQrdUgaZUv5U2wvCdMQZ5SNQRs6gTHhJwJsgx9dwm3aDtoSnMlhd4SEq5jEblM+SRFsA8ZMoxgVm6KCRoTls9ZpxsQx4SLhyFZGtGrot81jrgpnYFWsolHFWbyFNjBDFITA9a1EncgfCAESbTrpeIOaGF58LtBFQCJ8koLZBBNrRhOKm2W6wmD/QwDmpXCe+EQnrMydwOLLE08lWphzyE1qRVrl6vFIszfOEZxK/35nbgAxrZkmqhHTKv+LGldOCkNoAG5bPJJWMU3dEHLR7SZ4zmdrAo7o98kyoghbyVTqBpqcZ6pbQg5iSqNhNaeAoZUQNkzkSIQdq17jwcCDL5Dg7BSXCAvJcqEZ8uerrsR3jBGEe0JrMmRkNGMLeDi4KEPwE3+gAOIubEDrktnySsJvYjTG+8VyzPcOGyALSn0IHOkCBZq6AAUyc8ZEyuJfbCM0iZeGSzTDpKOy2kMWyXTaBdkb7w3THyGDgx7+SufJzYT1dArks1iFX9aWFCt63NislIPICq0BTA7AoowgwyLpX/uicLSgP2gSKcdvfx3ZRlgvahrJjsB7+AquY00K3noBjHQTEpBUY6o53f2ch232iW6ITdJsEqQY/xg7aU5C27TSo+ANvpXq7zEg2S+G1f3/4X4Qf/P/0EKdtriZe5/ykAAAAASUVORK5CYII=" alt="Box Domain Icon" width="24" height="24">

---

## Description
Define simulation domain extents and refinement padding.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Cell Size** | `Integer` | item | Base cell size for the domain (model units). |
| **Front Extension** | `Number` | item | Padding in front of the geometry bounding box (model units). |
| **Back Extension** | `Number` | item | Padding behind the geometry bounding box (model units). |
| **Side Extension** | `Number` | item | Padding on the side faces of the geometry bounding box (model units). |
| **Top Extension** | `Number` | item | Padding above the geometry bounding box (model units). |
| **Refinement Box Extension** | `Number` | item | Padding applied to the refinement box around the geometry (model units). |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Domain Parameters** | `Number` | list | Domain and refinement box parameters as a list. |
