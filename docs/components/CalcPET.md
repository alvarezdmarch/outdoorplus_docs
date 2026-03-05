# CalcPET
**Nickname:** PET  
**Location:** Eddy3D-Outdoor+ > Metrics  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAAQySURBVEhLlZZvTBNnHMdvhmJNxVRBUGGsXaHXApY2RlvFjbazLd2yUcCtRJbAEOaUTUBFgUh4JiTesmw9XBZxCenh/vWFpDcyIwtZ2kUzQghpiDGNIeZe9mVf9uUt387HdHepmd/kyd09T+/3eX7P9/k9V4ZRy80wDHnecE9l0JWXRytZVlD0v5JCfX19cjablSVJkkOhkMwwTJ92z+5x6zstybH1VeK9NiY4enrEUp3uNsMwemWAl4pl2ZSsUIO9KXvp91vc1MYSmVi/T84t/8INrz0kveIyV9/2nvg80/8nt9utjC+j7+bmApnZ+JkAEpj4XEAmgAytbZD2H+7ylY3ND5C9Mp5KxQBfb94mFHJx+Q6HTM4szPG1LufaEY9XMtocUll1rVSi3QWQQRmXilAAPECjgLlUhFDIB5MDguvjdhH+wKdEIpFvqVRK9rUFc7vKqzIaXRmn9Mfd2V8vUgAhJN8o4PvUTUIhgaGuGDZCNBqVTbZGyex9O2n2epIWmy1LIQ3dn6q8ca+m33+RAYLjHjPD9c7Wl4RCNDs1Ocy8ztYgUePhyVnxHlfHsjlA3vC+m1QBEk99RQHRrQlCIXiOx+MyMqHGd351fd4/MSogEwDgiQrw8GnrfwBYBswUfT8+HiUUgmeMn75+RvgsOsm3T/YL1Hj/xLCASXUPDKoB69vOohkMTLcK/OogB0gg6M9FIhHZFXKtfLF4hS/cws6eThHvHPF41IDN7eaiGSw9OUsuz7XNfzJ9StDr9fkdc6Lj2Erh7gLkdRubwjvVh5tSKsDWM2vRDH570kMAmb4bitWy+9Pob7Q3ZGcejHMUguX6sDucw+5qvdAbUwHSz4xFAbeWTgkLiQ4ekO6Lrlgg6MthrIatSl9ZvMCPLg7zBrMxg8xwtGC5VIBtqbooAFv4frqLIJNz0yeF4/43k7S4aM1gaeAN3V0qwOCgVhwZGVEB0PdRv1EEZOq7E/NGy940MkBwg8GQH0c76jya7/O3BXLm401rKgBKn6qwkiGMDYzW5SsYM8U6H7ZbsjM/dfF0C5//NjwPCGoEv2MYJl4IiOBFCC9brSVpi1WTxj2EMZNFl7Y5zNl69mAGxwo1/tfH5wmFcH+McL7ek+Jb4RZVJSfobC2WfRlJKifwhLVUZGh/Ta1WQjFeutEoFHqihPh6W0StrlT1MXoBqKrS565e3Rl79Leeczjq/j1SATCUSijGsRtmAceKEoJiNFor8Tm1FwamGsHaQbjC4GDQmzcNgtkdYf0KivHarFFAJhTyTczDN7ccwunZpwxaKL3JZJLoN6BQ6HO6HLk/H9VyKMbJ2RoBmdz76xjnaz8k7t5TMq5cjmKyA0IzQeD8mW8ySWVlr3Gnw7oVFOPU7EFh6PKB2P4DGv5lX69iwkyQKi0U3NPZGSoqdsT37tuReJW/Lf8AG8q7TcMg6I0AAAAASUVORK5CYII=" alt="CalcPET Icon" width="24" height="24">

---

## Description
Calculate PET (Physiological Equivalent Temperature) from environmental and personal inputs.

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Air Temperature** | `Number` | item | Air temperature (deg C). Optional; default is 20. |
| **Mean Radiant Temperature** | `Number` | item | Mean radiant temperature (deg C). Optional; default is 20. |
| **Relative Humidity** | `Number` | item | Relative humidity (%). Optional; default is 50. |
| **Wind Speed** | `Number` | item | Wind speed (m/s). Optional; default is 0.1. |
| **Pressure** | `Number` | item | Atmospheric pressure (hPa). Optional; default is 1013.25. |
| **Age** | `Integer` | item | Age in years. Optional; default is 35. |
| **Sex** | `Text` | item | Sex ('Male', 'Female', or 'Average'). Optional; default is Average. |
| **Height** | `Number` | item | Height (m). Optional; default is 1.75. |
| **Weight** | `Number` | item | Weight (kg). Optional; default is 75. |
| **Body Position** | `Text` | item | Body position ('Standing', 'Sitting', or 'Crouching'). Optional; default is Standing. |
| **Clothing Insulation** | `Number` | item | Clothing insulation (clo). Optional; default is 0.9. |
| **Metabolic Rate** | `Number` | item | Metabolic rate (W). Optional; default is 80. |
| **Climate Type** | `Text` | item | Climate type ('Temperate' or 'Humid'). Optional; default is Temperate. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **PET** | `Number` | item | Physiological Equivalent Temperature (deg C). |
| **Thermal Stress** | `Text` | item | Thermal stress category based on PET. |
| **Comfort** | `Text` | item | Thermal comfort category. |
| **Details** | `Text` | item | Detailed calculation results. |
