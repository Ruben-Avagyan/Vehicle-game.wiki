# Vehicle catalog

[Offroad](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  /  Art and content  ·  **Design proposal**

![Project vehicle sheet showing Spark, Typhoon, Comet and Titan](https://raw.githubusercontent.com/Ruben-Avagyan/Vehicle-game/fd114df8875399f7c1024168939d498f2d66d06d/Docs/UX/IssueVisuals/ux-11.jpg)

| Working name | Body | Handling experiment |
| --- | --- | --- |
| [Spark](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Spark) | Buggy | Quick direction changes and manageable landings. |
| [Typhoon](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Typhoon) | Pickup | Stable progress over uneven terrain. |
| [Comet](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Comet) | Coupe | Strong acceleration on a straight. |
| [Titan](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Titan) | Off-roader | Traction on sand and predictable recovery after a drift. |

Drivers can share any car. The garage describes the handling difference before confirmation. Seat markers distinguish duplicate choices. Preserve independent vehicle and driver data to support all sixteen sample combinations.

**Proposed data record.** Stable vehicle ID, localized name and handling summary, preview image, pawn or mesh reference, handling profile, driver seating transform, wheel definitions, camera preset, audio set and content revision. Do not encode the driver, a price or a permanent upgrade in this record.

**Existing starting points.** Check the `OffroadCar` and `SportsCar` pawn sets under `Content/VehicleTemplate/Blueprints` and the separate `Content/Vehicles/VH_Buggy` assets. No one-to-one association with the four concept names has been established.

Use [Asset production and integration](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Asset-Pipeline) for production and [Grid, driving, checkpoints and AI](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Race-Flow) for driving tests. Record measured data only after playtesting.

**Related issues**  [#17](https://github.com/Ruben-Avagyan/Vehicle-game/issues/17), [#21](https://github.com/Ruben-Avagyan/Vehicle-game/issues/21), [#27](https://github.com/Ruben-Avagyan/Vehicle-game/issues/27)

---

[← Art direction, motion and accessibility](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Art-Direction)  ·  [All pages](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  ·  [Character and ability catalog →](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Characters)
