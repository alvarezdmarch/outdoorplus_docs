# Building Material
**Nickname:** Material  
**Location:** Eddy3D-Outdoor+ > Building  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAQoSURBVEhLpZVPSDJrFMYn+0OJ1NRQYWk6fgsdNTIFrai0gdSMKCmUktJFVCihK20R+O4aKHI2keCiaZWbyEWgwYVcBC5dumzp0qXLuZzBERuL+8U98OI7M875cZ7nnHkx7O/DNT09XTSbzRzsW/ciGIZlMAzDJf/9VWgJgng4OzvLX15ecrVaDQWDwRKGYVWLxcInEgmeIIgqhmEW6Yv/FbhcLr9YWloqF4tF9P7+jgqFAnN7e5vV6/V1SE6S5Cf8arVa3mazNVoV/VVEDAZD4ebmhnl6ekIvLy8IID6frwQJDQZDM5FI5J+fn1m4HhwcbOI4zsO+JdmP4VIqlZzf7+cymQy6v79HDw8PSIRQFFV1uVx8Lpdjq9UqArl2d3cbdru9mslkOKVSKVTWkkzbmVgrl8tZq9VaSKVSKJ1Oo6urKySFgFyQAOSqVCoIIHq9vkbTdKNer6NGo4HC4XCJoqimTqcDyXZEALJarflQKMTE43H0E2Rtba0EFTw+PjIiZH19XYB+fHwwAHl7e2Pj8XgB7o2Pj7+3AcFgEBJkV1dXuZ8g4XCYgxej0SgnGk/TdDkSifAURdV8Pl/59fWVhUqkfqDt7W0BEg6H0fLyMre1tZWVQvb39zmo4Pj4mGMYhjWbzUIXqdXqhtfrbcKzjY2NJnQX7L9I5PF4vkBALpqmucPDQ1aE7O3tCQAcxwUz9Xp90+v1lkS5YrFYHjzZ2dnhW4C20cjpdHZBTk9PUSAQYD0eD5dIJJhkMsnAiy0IT9N0KZfLMaJcALFYLEJVkFNMLgAcDscXCMzB4uIiBxDwhCTJyszMTJ0giM+FhQVBAkgEv263u24ymap//vypYRjGHx0dFaRDh+bm5toQiqI+3W43HwqFeDAeIJubm/zd3R1vNBpr0WiUFT2x2WxltVpds9vtggdOp7MMlXQB9Hp9G2K323mO4/hAIMDPzs7mHQ4HZzKZeIQQD20JnsAwptNppnNOUqlUVpSrC6DRaNoQMRkAjEZjXqfTlcR70JZid4EnPp8vL514gHQBJicnBQhJkoyYLJlMCh8yv98v7OEeSCCdk3g8zh4cHHCdkC7AyMgIGh0dZUdHR9tyXF9ftxdcw1pZWSmLxkvn5OTkJHt+fp4FSBdAJpMVAAKViABxgVTiHr5HYgt/BwG5vF5vVxfBiXQhQhQKRQU6giCIBkgDHQUrFouB6aXOOemEgCfz8/NwGMGp9+0pp+3p6XkYGhrKQyVTU1MMSZLlsbExOAcYHMcr3w0jQBwOR6G/v7+IYZhBmvS7cMlkshccx7Od3aXRaDjpxMMwDg8P/9P53flNRAYGBt5VKhUDEJVKxYnDaLfbWYIgyiAthmGD0hd/E7hMJrtQKBSliYkJjqIohiCIUm9vb1Z6av3fAH+KfX190CEL0oc/xb9a2KL851etQgAAAABJRU5ErkJggg==" alt="Building Material Icon" width="24" height="24">

---

## Description
Select a building material by index and override its properties.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Material Index** | `Integer` | item | Index into the material list (0=AsphaltConcrete, 1=CalciumSilicate, 2=Hamstad5Brick, 3=Hamstad5Insulation, 4=Hamstad5Mortar, 5=HamstadBrick, 6=HamstadCase2, 7=HamstadConcrete, 8=HamstadPlaster, 9=Impermeable, 10=PorousAsphalt, 11=SabaBrick, 12=SabaBrickMod, 13=Soil, 14=VanGenuchten, 15=VanGenuchtenVapDiff). |
| **Density (rho)** | `Number` | item | Material density (rho). Optional; default is 1600. |
| **Heat Capacity (cap)** | `Number` | item | Heat capacity (cap). Optional; default is 1000. |
| **Thermal Conductivity 1 (lambda1)** | `Number` | item | Primary thermal conductivity (lambda1). Optional; default is 0.682. |
| **Thermal Conductivity 2 (lambda2)** | `Number` | item | Secondary thermal conductivity (lambda2). Optional; default is 0.0. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Material Settings** | `Generic Data` | item | Building material settings. |
