# Deconstruct Weather
**Nickname:** DeWeather  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAATISURBVEhLrdZ7TBRHGADw2b3b2+MePAxYDK9r0QO1pVgFLFq8PsBapLaWQpUmEqE1oFEjUIjVuNqqe9bq1Vg5asxti1qQWBZ5HTYtewKl2pFVUI6BawlgjmB4CA3aP5q0mcYl60WQNv2S/Wdfv53vm29mAZh9GLwJf1uo8lkOAGDyvDibwA/5ep7E5zRAVxRDvSKU+IlMsZ+TeU39Ae9DBFqmuX/GiH54SJEZpYziLfqvWZtPI3PGp5WRkE98m9kYej0PAGA8nnli4K/aGU6EclvoTVy5/lvmnL6SKfWpZ+TIC6okIV6Vbl9ImVrn+QcN4Y95iM0YhgDC27JeuZLPVaVxp7UH2Yt6GyNHNnnt4pLUGXy4IlrMz9rTH71w6QRnrkThYcbJuCUrJmeCmEQykj/vlcM2eO1jarWHmSPqHZYceiMnR2KpFcKWtFx3enLGkLtpAt5pnoQDzQ/gQPMf0LLX5tqW+dFQWIjhT8/6mDYoF/MX6Ay20WsH871XISMh1drjjIRsoN8rM5KR4pa0HPdg0yh0N41DT8TlmBC1Gj0GGuWIqZVOZw5RL1vzlQnc45Bc1UYuXhEjGMgQZ2Js0uBZ83nkiVyv70btDQOdN2sHxZCQkL9wyqeAX+h1DEZa6E0MRg6oUqwY2atKt25Tvc3tVm+2spp8Cy78Ke0JNoKMED/dzvZi5HaDq7OtvgtJI6myOjq1Wm2vvF9M16nVjBxZS0bawwKCxjenZgyfN59BOWlZbmNA+ND79FtlGfQ7ZSe1J9lQhcF51lLW2ycMip7pKigocAMAxqaAm9QqRkIyyEg+JSFp+J6AYN/lG+236n5Ggz92iSOOPpiTlu1OpFbYX6US7GupZD6QnNe7IMA4VJBV1C8hVdYfOgEA4iM16KDiGIzYqFiLaWnc2LhwC94TnBAjo0I37LHDzo66a6ijDqLXX0oaW0cl8oc0H1vy1HlWaXZJyDfmCmQ0GnENphrQ5FQ8z2AknvBtbSutap8QOqAnMuL4FWKk+1KbWLg5rz9h2cqxCHK++CGdzZ3Qn2YX6CJdpeZyFKJ/5g4AwPbICFIJX/tz2jmuqLDw0QlBhBPCDfg4BKdrxPEbxOkadgzAg9sP9L6oiBUwku2VwyXT6/m5ZBAu8FSz+ep0OvEi+xm6L1yFk8I1+LtwHU6H3K5pRXgkcmT5oti7GNlAp5Xt0hRZccfLgePHjh2DD4QWeF/4CT4JuV3TgqR0yZFzZg4tNiwalUYyBQQFBVX39PRUP2hsmhXirGlB8prIka5L7SJuRLysAAAq/6mBTqdrwMBd++X22SDOmibkWXg5krrkzY5i7VFWnqKdW7duhS1Xrly9+h3f+ySkq8aBPAsvIXh2BWoChtWEuthzsbNlZmbCkpKSxqMHDw93VlW7PJEK1oIq2C/QV/vN/RXsl+gCewpdYItROWtF5expVLznc1eEYT7u3mk3H3xBqj4+xIVA4XyD0AhrCK2wmvAWkog5QjShFxPJucJuZRRXqFzGpZAL7AAAPC3xPvCvt9DM5YSqsYkIZpEigsHNuE/xNIc7vpZaxa4hgnkdUBX9lxfLw9cbkEXvEjo7RvYTwdx2IrjsKYLGm/7Ucvx/hMEfkJV+QIk3kln/tvwNkMd3NTaU9xAAAAAASUVORK5CYII=" alt="Deconstruct Weather Icon" width="24" height="24">

---

## Description
Deconstruct a Weather object into hourly time series values.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Weather** | `Generic Data` | item | Weather object to deconstruct. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Dry Bulb Temperature** | `Number` | list | Hourly dry-bulb temperature (deg C). |
| **Dew Point Temperature** | `Number` | list | Hourly dew point temperature (deg C). |
| **Relative Humidity** | `Number` | list | Hourly relative humidity (%). |
| **Absolute Humidity** | `Number` | list | Hourly absolute humidity. |
| **Pressure** | `Number` | list | Hourly atmospheric pressure. |
| **Wind Speed** | `Number` | list | Hourly wind speed (m/s). |
| **Wind Direction** | `Integer` | list | Hourly wind direction (deg). |
| **Direct Normal Radiation** | `Number` | list | Hourly direct normal radiation. |
| **Diffuse Horizontal Radiation** | `Number` | list | Hourly diffuse horizontal radiation. |
| **Horizontal Radiation** | `Number` | list | Hourly horizontal radiation. |
| **Normal Radiation** | `Number` | list | Hourly normal radiation. |
| **Sky Radiation** | `Number` | list | Hourly sky radiation. |
| **Global Horizontal Radiation** | `Number` | list | Hourly global horizontal radiation. |
| **Total Sky Cover** | `Number` | list | Hourly total sky cover. |
| **Opaque Sky Cover** | `Number` | list | Hourly opaque sky cover. |
| **Solar Elevation** | `Number` | list | Hourly solar elevation (deg). |
| **Solar Azimuth** | `Number` | list | Hourly solar azimuth (deg). |
