# ABL Condition
**Nickname:** ABL  
**Location:** Eddy3D-Outdoor+ > Air  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAQ5SURBVEhLrZZvTBt1GMef6/V63PXv0TLadUALhG7CxDFCyuRfO5HAMkAdGyqGzkxwf3AyO+0YZD+RmdOReLoRmywmPzeydP7JuvlikmXpzZlcjC8as5i6mOVifEGMLxrjC+IrzA/Wplw7xeA3edJr2j6f3Pf7PL8rwPplMxRVR3i+4RC51n64IRlMNf1275S02XdZFDaN4ZqaHaqBdu/Tfu8/S292+82+UdEVuIOsVSfw+BuimkwmlyORd9Ku0rlZC98nAZhatL9bjzx83XDE0XtDFNovSoE9o8lEIrFMRADkej01PDyMtI1tjK8rZNl/SbKPJlHJ8PfI0nQKW3a8hS11J7GxfDBurT6BhfJxLLiPY2KXXTiGHaYj2MYOfKGnnDEA6AeAjoflyXamt9T1c/tnRWEqhYST95D9+A8oAyk98B0qfUZBdn9UstaEcb3/JcW98xYqq11AZVU3UUXZV8hbch15zdeQQD9/wQDOvHw62L3hmPn0HdF69j4qBBE6P5H2PHdoNYOJmbSzMSYWgmzmRcmhD80DwOAagPHiL6hoJBrl9s3gXAixq+PZoxvOoMN4+VdEIObzKiIQ4wtzUQIxdp3BxuAUNrVNYr52KJ6bidUXxiQTTmiTzY6BeG4mACDmZtDBXV1EuRDz6bsi1zeNTQevSBm7rH2fSqbmCVwfOKiQTGwN70YJxP1kAmntAoBQ1p8VwPXfkBZiPfczMr16VeJ63saWoXmpLzSeIrceCoWWTduPxBxdcdHVfReRPdFC8gDswu+oEIQf+1xqGzyWzUBV1TyvH1VrMmATaVQIQjf0yMzjPTKzvVumS7emmMoWhSnfpRgqO2WDt1M2lO+WWXdQZl1BmdsUkDl7u8wVt8kAcO3hLqwCGOUPpIVQNucixVnSTPCVOAmeZEKCtx2+JfLNYzGSSe6e5NqVZxGT/BMRCPPZPVHX2ivrdvXKwLBLALBMXgmIrmlVmNpumQu8HsuMMN90NFYIkgegU0toBRL/UQSTLb3SGGCZ4i1pUrot21Lkvc7bkAQ9u2R97baYma7iF2+KZLpyIXkA6sFfiL6SkKiyKpVyuBYzgGwx7JKuxKPS21qVYpcnbQ4n8o4Va+Bc1NbyXpRA8gHvf4ypL7+RqNanFW1zyuVVKadXJZkQCHvgLCYj/KhjhYywFgBQv7OfisYk6tsHIpRXqVoIGIqWdL6mpM7pVclkZfZEC+EaD89TbPEsADjXAlZlg70DIWpmDlPTFzA9+RGmT32ISSa6xqBC7kTneSxVdOaGlLuMBGIcOB+lhQpyRPi1TQvJAyPhCH37vkiCp/y7Fcpdqeq6h77W7gk/sTCr97VnngNF2kb/rIpqP/WmKGVGWB/+AGf3BP80o3/q5RjoDZMb/xPQHBykxUsSsYsso35kGlPFruiaJ9b/IBtsfSJC+eqJz9kj4N/0NwChmYSt/fmtAAAAAElFTkSuQmCC" alt="ABL Condition Icon" width="24" height="24">

---

## Description
Define atmospheric boundary layer settings for the air region.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Wind Speed** | `Number` | item | Wind speed at the reference height (m/s). Optional; default is 1. |
| **Reference Height** | `Number` | item | Reference height for wind speed (m). Optional; default is 10. |
| **Wind Direction** | `Vector` | item | Wind direction as a unit vector. Optional; default is (0, 1, 0). |
| **Roughness Length (z0)** | `Number` | item | Surface roughness length (m). Optional; default is 0. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **ABL Settings** | `Generic Data` | item | Atmospheric boundary layer settings for the air region. |
