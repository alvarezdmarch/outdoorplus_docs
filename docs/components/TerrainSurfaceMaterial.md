# Terrain Surface Material
**Nickname:** Surface  
**Location:** Eddy3D-Outdoor+ > Terrain  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAO6SURBVEhLrZVvaBNnHMd/7TU50zTNvyZp0nS9pFRToy4mU6sZ7DpjBpbWlBWxtS/6QmQdinFotjdjj9PabAgeY9nllhe7gS/iC7F7MzrGaESkbOKyIRJEJIhIEBlhiBTZi5PfLVfOSyJW/cHDc/ccz/dzv+/v+QOwhohuoNm3vfqEamgGAM4DgEU1tvaI9OkDn46YSen0W+lvJ53iybglCwCXQ6GQlEwmJbvdXgSAkHbey4Tl0PvG5GKqm6vyfeRf3ke+mewSg76uCop7zG1yzzCMFIlEqrWMXi7eC+gOfH/Iyj3ke8gjvpf8w/eSI3s6F1BwcL1/5dSYPb90wsvhe7u+ddlms5XxuWZZ8+hztg19PtHB3edd5AHvJhXeTRTIDj9dZFlW+vWEh3uc8ZEnmX4yMRqv7vSvK/KTLtFmpGRIzTJGq80cHTWQq/OWdJl3kHu8g2ghY+H2AgoodiFks5cu7YvtrDzNDJD/MhvIh+HOAmbo9/vRstUFEZqI6hZvC1ZyR7CSu4KdNIIcjBoXMYO/5jxpBTJeg94+7UsrkE9iNtlKh8OxpADYm4KJnJo2iJlZY7YZ5Osps4gTz01ZRawJQvaF2wszMzPSFi9dOh6zLmQmnSJCtPVg/xZMBCG/zZvSX04bxIupTk4L+WqqU8QMEPBzysVFAk7Zc4vFIu39YPcKfsO+36Er47PaIrYoGIkCuSWYST7VwZ2ZNoramuDEbjO1ujyDXl3pl1Q3h3Z9MWbLY00SiYRUA6wWmr0hGIkWgjVBy76bNWUVCE7Ehn89vJFe/nPOk1bsQsg7tawAIKmIy4DrgoE0g1yZt6TPTHeIl1JmzmVurcR2BWQLUAj70dhQBZcwZgMA0rGYeQE1nwP8nqPJiyBoV39Pa8XtbKmmEh15pSajYUNho7etNLRtq1wDLDpmUgdYztGkEeTCZ+3cjkGqGAyCtH8/SMPDIG3fDtJAD1X+KWXn1Pvkx8NdWcWuOsC1nI5oIfEwVQish5Xx8f/FFQD2OIZQNqhf/mPOmVbveITUAa7mKKJAPk605Qd8LVVFTN20YyMjIPV6WlY+2mNcUEPqAFdyFDk7S2UH/S1ltEAr3AygHt/kp8q4GRFSBwgHQfZZbUej1gygNNR4d1CPh91zAMZggB/eBCAUAomm4XKj0xSDNZlg6VUsikZBwrnaP28WrM0G5UZi2jF8d7uhvKbbTBVJlwuq8Xg9AFcPwwAeCVjQ17r0cfJ5FENRtAJrhZd+M59fNRi9Xva4boW8KJ4Buv6F104McK8AAAAASUVORK5CYII=" alt="Terrain Surface Material Icon" width="24" height="24">

---

## Description
Select a terrain surface material by index and override its properties.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Material Index** | `Integer` | item | Index into the material list (0=AsphaltConcrete, 1=CalciumSilicate, 2=Hamstad5Brick, 3=Hamstad5Insulation, 4=Hamstad5Mortar, 5=HamstadBrick, 6=HamstadCase2, 7=HamstadConcrete, 8=HamstadPlaster, 9=Impermeable, 10=PorousAsphalt, 11=SabaBrick, 12=SabaBrickMod, 13=Soil, 14=VanGenuchten, 15=VanGenuchtenVapDiff). |
| **Density (rho)** | `Number` | item | Material density (rho). Optional; default is 1980. |
| **Heat Capacity (cap)** | `Number` | item | Heat capacity (cap). Optional; default is 820. |
| **Thermal Conductivity 1 (lambda1)** | `Number` | item | Primary thermal conductivity (lambda1). Optional; default is 1.35. |
| **Thermal Conductivity 2 (lambda2)** | `Number` | item | Secondary thermal conductivity (lambda2). Optional; default is 0.0. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Surface Material Settings** | `Generic Data` | item | Terrain surface material settings. |
