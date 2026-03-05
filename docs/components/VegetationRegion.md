# Vegetation Region
**Nickname:** VegRegion  
**Location:** Eddy3D-Outdoor+ > Vegetation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAPqSURBVEhLpZVdTFtlGICfGCQCA9qV8VNaKOVn46eMWWUwWGiRn+kEG2FKAwvMOZyJm2xEMcHFj4h6kpHsaLakqMlOMjXFuEiyJdQLs3qFiSaNF4YLL3rJJZdc1rzFg+XwE4xv8qan5/3e93l/vu87cHixnQ1x1XeGN+XZavxf4qojdHkeffE31PgtjJGbfF1awbB13X+Wo+W09V9Cu/0z6s4vqHurKO0x2v0/UF/+yvxLl9CP2Om0+h1GPKcH+eD6ItrcI9QnKygTEp7BkEoE8uBP1MdL6MEhlPhYg+wlNu/zTAzPot/4FjWzhJr9EZUJ+eh7NKkkE7L0F2r6Lnq9n6v7zsfhInT2Itrle6i3vkJdu4/aCzJ8E8NslxXyMIkafY+75VW75xNo6ic6OIt28XPUQZD3H2zN5FSQeMcgMSvk04for0/xAzCyA/DKHKp9jEjrMEbZcVbrBupSpdUkrJDBdzCeO0fMP+lPifaMsiyQhRW0N+YwZCZSCTCxA3D+FkogZ8aIOP3O1OTvk+kAXWMY568TMSEy+BKfY1Psoq6WgnWvj4SrlrWFn9DMSnYBemdQAiksYW3ou6G0s/zmFLIu1RT7HJtXvkAr9rAWUIG0XVRsorLW3ZidNNu1C5BrJ2l3kajpLV83nUUddY5U+FE4NbA4kKptJe5pZlWeTXv7dPsOWEeImLspOwlpyLbckaz6FvpS+c781MSTiW0nCW4+u/0FydIaEp6AZ8d7UyWG+Muzs9W5YW5Zm7fHu2EuOtbo2LRXZCcls8xWiErg+k5iwXEMCSQZy5xMu7TJbK8ka7ZJyR9zkTgFp1HOk8Tyi/+dh6gE6wxjlFSTEB+pVFpotimzKrFJZ9KAzJ5KkJpuDIHU92MUeVmVzCVIUW3+RmM3yzX9Vdu7SGy+bmLO5oJ1d3vZ9nvRHHvOEwG0FJ0o2jCr8IV9qdKTLNcEtyCyu569QKShh+jQZ6iKZuLWhDpfI9o/ieFt2To/UomoCRAJ5JYTzzpCsqCSeOMI2um3UR3XUCbEPCflPuKZsxFY+xBROSevThMJjhEtqWINWMm8AAO2BqLOF9CPj6J846hTV1B7QaSSoxUkXG1lmxJcMpbDmHniBWI9B2QXEjrWil59AXUQpOllDPNacTcTP3cDPfPu6rjANzkFLAClOwD/iC3XzYTrgErqX8Qw2yUzCd9GyQXZM0mksBgDaLMG3Us89kZUdQjNCqnrw8icSe+7LDgb0rdnCHjGGuhAycqnrcSPngkxt3BwivnKVqJPZfHhvh+Zw0qek5HKLnSBVHVhVHViZOcROexn8rBiKzrB1NN5PJZdZzXuJ38DLoFgG6O9KIAAAAAASUVORK5CYII=" alt="Vegetation Region Icon" width="24" height="24">

---

## Description
Create a vegetation region with properties and mesh settings.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Vegetation Mesh** | `Mesh` | list | Vegetation meshes for the region. |
| **Leaf Area Density** | `Number` | item | Leaf area density for vegetation. |
| **Vegetation Properties** | `Generic Data` | item | Optional vegetation property settings. |
| **Mesh Settings** | `Generic Data` | item | Optional meshing settings for vegetation. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Vegetation Region** | `Generic Data` | item | Vegetation region object for the case. |
