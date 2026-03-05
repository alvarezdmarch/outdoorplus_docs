# Weather
**Nickname:** Weather  
**Location:** Eddy3D-Outdoor+ > Simulation  

<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAASDSURBVEhLpdV9TBNnGADwK23t2lKhIYWFuYEfc7PD4MwoTlFqAiOTuEEcRSB8OdyMjEkynWNj4QX5qJrN25BRshhqgMimjUArFEV6XQVEXnZrK20PKpWOlA8FlA3N/tvexOpx8rXtSS655O6e3z3Pc++9GLby8N/KjcuK5qfno3Pmxf8VIeyNCQeFxcoaMQmqxXbwoe9ZPJy7N4t537+O7dyILft4yaDOrw3U+hnAOb8e4EUqxS6QKCjC17N3yJnPLRvRmPTFeE50frngK/wn0QXQILq8KFLkD5Vx/GMAw7BQZp4FY6ePNOsLXiquFZ4Bl4XVQCOqBUshn63W4N8FjIEjq/V4BC/90KLzCWe/JD/MjcKv8Y+Ddn4RuCKsAEshifxDjQhJi81xpggr1AdE51R5ftfwdN96/FVu7H5mfnkK542mn3lpSgP/CFgKieclNuGi88qCjCJb9nsfj1i1d8mCzDKb+qSGSt1Q3JwtqlfJXsjWo5zzgB5eMijn7lYd5exSL4UcT/rcXH+ygbJph8gx0zT0mB5Cj2kWjt6Yg8XHKiZUZXUuhDwH9PHeBwjp4mUChJSs2qtiItvZW4kTyaB33DQOx0334LhpCiJkoN1p+7XNQSGkWdVpixcUNGIYNu8zlvdz4wAdQe3K4bzd+C4nXB8ZFEZ98OYe6451kcNCFn8mPSbNadfaSef1YYu5zUqNEGMkvZJmlcEWHBw8HzBzowEdQe16XfLKRF15lfN2601qrNNBThlH4M0Gg2WbVDa59uW1f/Vp+mz0SrxIdcEFMiAgAH26zwArNxLQkXW+ktE7zd3kA4KC08QgHNJDm7X1FmVthZRDb7bteitq5h1Z7BizXQhBg1coFN30tSG3s8OBF8nwCWk6lVfgekjchg8IO/QiU8Y7ECGoksEWMykW+v8pYAlm5Jvl7ivVrTYvUvRR+eBzQ6bYrwGE4OyNqvVC8egs8RucJayQiaB2TRmHIULuG3+HjhYLmbIneSLEN2TUrnWQNxp6LZWF1c7AwED0U3wGJLN89TulYZOfJKV4Tucddc0SJFwIGdD1UKgSOnLPOApRy/bHp0yUflrmQuuEWUF+XpLC84joho+IXjhH3IJ/EP1wIWRA10V520VHehp+sezeHO0OEgTdz+EfVs8DJBKJ67HBBB8TXXA5xK7rougzYVZibxkgpaHS6XlAVFTU7KT+qmUliF1nopiDZyJVhZVODMMSngKhoaFO99CQ1t1xnVwOceiMFHPwdGTwqtVS9U0lidr+FMAwDAAADHNzc7WDsN8w2dFJLoY4dATFHDxC7nZYLfZuczfKIZPJXBiGbaEDKGpjYmIoBNXU1Bh+OFHq0ihPURrlaeqS8lvqkvIMdVGJUz8WK90XlWepLw/kunMVmZ5cRZbnYFLGRFpKqhPH8fYnyRfdTtHKQ8PxHglhGEddyhKrS1iB6hLWGvU+VqD+a/YGdSFnk3obS9L0JBn9mYU3nKUiDFuV8D1LgqPFWMxaoz7P3qSM9ZEs+pb/NfzjMFFWBEu48v33n/gbJ4+mLuZ5Q4YAAAAASUVORK5CYII=" alt="Weather Icon" width="24" height="24">

---

## Description
Read an EPW file and create a Weather object for the simulation.
OutdoorPlus

## Inputs
| Name | Type | Access | Description |
|---|---|---|---|
| **EPW File Path** | `Text` | item | Full path to the EPW weather file. |

## Outputs
| Name | Type | Access | Description |
|---|---|---|---|
| **Weather** | `Generic Data` | item | Weather object containing EPW data. |
