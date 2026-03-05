# Case Run
**Nickname:** CaseRun  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAARBSURBVEhLldZdaFpnGADg833nHH+iRq3pkrTGaE4aZzVqtWn6Q41RE2OadSZjK71Z0sHY3ZpCYGG09CujzIsN3XaRlFE8Y5R2F0PpKM3YGTrmCGGIlFJCLlZhgxV2cQK98aIXjtfkyMkxdt0Lcvw55334/t5XitobdsVnedg7UVfWxnh4iqLCyh9fKUwmU52iKAJv5V93UPrlETZSvGWukBXzJolp3s8bUU9Gcd9/ByGkXigU6rFYbHsXWvAy3nzG8E0qayyQ28Z1IiGfmEqpEfVcfve+VwsAkslkHa65XK4+5BiqzbAz+TuGHPnW+JAoka/MVXKl837GxgQfUhSVVOZrCUg8EY0978fdW6+ZumrZbLYOLw/n2T6nns23Q76wPCPv6NO8hebuvmwdCQCzsTfECOMVIoxf4PDhJ07HUANKp9N17sDgs0vay3w75HPLNhnVzK+pkTGlXJ/wRcadB2AuNiNGGbcgIeNMULDh3q2gP/ACpg3ucVk81XntEr8fcs30ODXVceOecm3C6+oLjRHMRKeeT2CnoERO04HiIdzzNDYea0CLi4v1Pprb/Fj/dUZCLupu8u8Zbq/CSFqA39VvNoC52LToxz3l49i2oURCzAnhFBssHsQH/1xYWGjsOLhytLcyoXk3Lx9JC1Bm401gEjuEMTxQ9OHD5VN4sKREQuxJIUAfK+mQTpSgeGSqFlBNFm+afk4B0gI8Ysd2gYQYx/0CIJN4UDiN7SUf7iufpY8W5dPlxs5ygA6Uhmn/hvVAnyht7XgkUQuoEsUW4DE72gQS2CrIEViT47h/w4vtZQ92lI9h54Y0krPsGeEMGxJc2FOWINh1HMdV4aA2gU3atwtMidOoV9gPgTUBRDldgLiwuwnASILBIFSDxSawRTt3gbg4jbqFdogX95XlazJCD5dMqPMf2FU7UzRVO8GGWqfoD7p/B4jGxXOoS2iH+LC1DCMZxUdKFmT8W76bfLRv/UvDrRSc+BagirobwFvRSfE8MgvtkKO4+5EVmZ+Gw+FmYhd2VFIdS5nvDVnyneEugdrVAvyFjDLAICiRCD5U7Ef6RmLpRHssXPWa6sLqA92n5AddmuR0K0RCWoD7iM3sABNiEnUIcsSFDE9ed3A1KfGwxV5dYkJ8QXuZ/KT9iPyovU7kyIruM6hFewBTJ0UtS8As0giAuJGmkViqqv4B5/Z5bFuDsvKbep78ov6AKJFZJpLXIM2Kstg1AoCJ8fEXTorecpgtzT3tHziyfQn15OEwXmXcPJQVJXJFFecHUS+0U78ybzMgobzhJCLR2jTqKMIWhnMCh/EqPcRDWZGQVXY6M4Ks0Nmah6ptQOJKpbKnZZ5EqsKvyJqSkOu0g4eRPGDHUglkzesp1fK+07Ff2O12aPpZZdPvpPDy20i/BsgNZOU/RNZ73UgNTb9t92oXL3vA3kXhnJliCv/nb8u/0MZ33Fp1vdoAAAAASUVORK5CYII=" alt="Case Run Icon" width="24" height="24">

---

## Description
Prepare and run a UMCF case.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | Case to prepare and/or run. |
| **Prepare Simulation** | `Boolean` | item | Prepare meshing and case setup. |
| **Run Simulation** | `Boolean` | item | Run the simulation solver. |
| **Parallel** | `Boolean` | item | Run the case in parallel if enabled. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Case** | `Generic Data` | item | Updated case after prepare/run. |
| **Logs** | `Text` | item | Latest execution logs. |
