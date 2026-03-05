# Deconstruct Region
**Nickname:** DeRegion  
**Location:** Eddy3D-Outdoor+ > Meta  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARMSURBVEhLrdZfTFtVHAfwc+/p7e3tpf9sC1wv0HUMdFZhDgh/YtbujyGbRqYhMDL5Z0zQiAEcG9M4PROz3GkgHQVGtmHO/mhaBqMvRt6KMcLTwpMjPp0n08c+7rHmd8tZSuvGkvlLCDz03M+93+85tyC09wwghPYhhNxIkgaQaBk1//4fJyVgTATVYWCHiwhWKxUkKYpEEeAXG8nuOoQEcRu7PBT7NYI9XhMSFJUIskwEjKMIoUjhumfNoUQikert7V21lGqjUnVtVJAkhr0+KumVBDudNJVKZflPIpHIjI6NbWuaRndi3HMi2Ww2G7txk6mtYaI0NEMkzFKqUSlYDU+wC8hkMvBx83dvX982QuiTp/aDy/SIpSoYN4Gbt5gabieACDYbs2gVVK4JERPJi0sPVtPVZDLNEU3XKRIEiO1M4fUjtvqmpNLQkgNuLTJHewcBRFTszFoVpHLoTWIiFQHDjIt34nAYf25sPIZ1Fy5MbCFBMBBC8cJuIv6xSwQQE1j8ibk6egggol1l1mAthbgA4XHlIzOxGIN1U1NTaQHjBSQIpAgo+/IqKTnxLoUPTs9fT6ttRxcAEVWVWWtDlHcivxIyeFwcmYnNmsDklSvbud0l/QcwGSPOkx+YQIzeYe7OfkNpbKOibEvLoTrKO9kVV3lFtCy4f40x8/rZusamJN/CRYA2tUicHT0mMHv7LvMOnSee/s+IWOJkUtX+NTX8tgGIcrjFkN84bIhu79rp7u6tvx49MvOfmZ1lEJd5GBW1GNCvJ4irqz8H3L3HoBNAsMPNlMZWam9+a0HSA2uFW3Rjc/Px0MjIJi5/2eCdAFIEVN7+lXg+HNoBfmbQCSDY6WFKa5i6ugeJ7fWGtenYXPrqtZnM0soDUwBo4tI3W4XFFwGBld+JZ/DzHHAvzqATQLDHy+wNbeuuzv4oIEpdI4XdpTS00uNdZ9b5k3QPfLSejxQBwd8eEu+n4yYw90uCQSf+8ckodr+ULjl2ivJOIC6+haGT6bl586Allpcz+burCKj+42/iG/k6B8TvM/+5y3FAsNfPSk6+T3knPC6ONL7TYZ4d2ElSsCbKkSKg5uE/pPT89zlgaZlBJ1A89pUy53vdlHeiHjlB4Uk4Ym8JR59s0yNH160HDi4AUgTo1+7EfWPfmnczd3+FQSeAYL/GXJ19lHeSHxdHlh4kzSImvpvcgsNoDR6At+vu17jaHI442k+b76L55SSDTgDB5Trz9HxMIS5A8uPiyEXjxy1Yt7SykpFrXouKTmfRy45PBPb4uR+mGHQCiEXTmWdwmEJc5mHMi4sjTV1nk7BudXU1W3TnT5l9rq7B0cBSyrDolcw79AXlneTHBYj77JCh1DcR5PW+WniRPceiB1oE2bbtG/6K8k52xXX8VBTrgee642dNCpdpxH/RiOYO4zD1jV825PqmF//S35kn/7bY244NyAfrYQs+1/cvzL/wf3ZWSQvWAwAAAABJRU5ErkJggg==" alt="Deconstruct Region Icon" width="24" height="24">

---

## Description
Deconstruct a MetaFOAM Region instance.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Region** | `Generic Data` | item | Region to deconstruct. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Name** | `Text` | item | Region name. |
| **Type** | `Text` | item | Region type. |
| **File Containers** | `Generic Data` | list | File containers in the region. |
| **Setting** | `Generic Data` | item | Region setting (if available). |
