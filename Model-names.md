## Current naming scheme

**idea:** A 3-letter subscript where the first letter describes the growth scheme used in the model, the second letter describes division, and the third letter describes the respiration + exudation scheme. Net growth/respiration is marked by an extra symbol in the subscript. This scheme generalizes better to the non-core models we may have in the appendix (`m6` and `m8` have net growth/respiration and also size-dependent respiration).

|             | position | meaning |
|------       |----------|---------|
| growth      | 1        | **b**(asic), **s**(ize-dependent) |
| division    | 2        | **m**(onotonic), **l**(ight-dependent) |
| respiration | 3        | **x** (none), **b**(asic), **s**(ize-dependent) |
|             | 4        | extra symbol "-" indicates net growth/respiration


| working title | proposed name     | note |
|-----------    |---------------    |------|
| `m2`          | m<sub>bmx</sub>   |  |
| `m4`          | m<sub>bmb</sub>   |  |
| `m5`          | m<sub>bmb-</sub>  |  |
| `m12`         | m<sub>smb</sub>   |  |
| `m14`         | m<sub>slb</sub>   |  |
| **non-core**  |                  |  |
| `m1`          | m<sub>bfx</sub>  | requires new letter, using **f** for free delta/division |
| `m3`         | m<sub>smx</sub>  |  |
| `m6`         | m<sub>sms-</sub>  |  |
| `m7`         | m<sub>sms</sub>  |  |
| `m8`         | m<sub>sls-</sub>  |  |
| `m9`         | m<sub>sls</sub>  |  |
| `m10`         | m<sub>blb-</sub>  |  |
| `m11`         | m<sub>smb-</sub>  |  |
| `m13`         | m<sub>slb-</sub>  |  |

## Older proposed naming schemes

### "growth-division-respiration subscript" scheme

**idea:** A 3-letter subscript where the first letter describes the growth scheme used in the model, the second letter describes division, and the third letter describes the respiration + exudation scheme.

|             | position | meaning |
|------       |----------|---------|
| growth      | 1        | **b**(asic), **s**(ize-dependent) |
| division    | 2        | **m**(onotonic), **l**(ight-dependent) |
| respiration | 3        | **x** (none), **b**(asic), **n**(et growth/respiration) |

| working title | proposed name    |
|-----------    |---------------   |
| `m2`          | m<sub>bmx</sub>  |
| `m4`          | m<sub>bmb</sub>  |
| `m5`          | m<sub>bmn</sub>  |
| `m12`         | m<sub>smb</sub>  |
| `m14`         | m<sub>slb</sub>  |

>looks good to me... maybe just differentiate the two b's? For respiration the letters could be: **x** (none), **g**(ross), **n**(et growth/respiration)? So we'd have:

| working title | proposed name    | note |
|-----------    |---------------   |------|
| `m2`          | m<sub>bmx</sub>  |  |
| `m4`          | m<sub>bmg</sub>  |  |
| `m5`          | m<sub>bmn</sub>  |  |
| `m12`         | m<sub>smg</sub>  |  |
| `m14`         | m<sub>slg</sub>  |  |
| **non-core**  |                  |  |
| `m1`          | m<sub>bfx</sub>  | requires new letter, using **f** for free delta/division |
| `m3`         | m<sub>smx</sub>  |  |
| `m6`         | m<sub>smr</sub>  | requires new letter, using **r** for net *and* size-dependent |
| `m7`         | m<sub>sms</sub>  | requires new letter, using **s** for size-dependent respiration |
| `m8`         | m<sub>slr</sub>  |  |
| `m9`         | m<sub>sls</sub>  |  |
| `m10`         | m<sub>bln</sub>  |  |
| `m11`         | m<sub>smn</sub>  |  |
| `m13`         | m<sub>sln</sub>  |  |