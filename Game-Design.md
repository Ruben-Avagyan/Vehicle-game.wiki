# Local racing game design

[Offroad](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  /  Game design  ·  **Local release target**

A local group selects a complete collection. Each participant can reuse any vehicle and confirms an exclusive driver. Optional bots bring the total to eight. The goal in a ranked series is the highest cumulative points total. A solo run without bots is timed practice.

```mermaid
flowchart TD
    Menu[Main menu] --> Seats[Local seats]
    Seats --> Tracks[Whole collection]
    Tracks --> Crew[Independent garage panels]
    Crew --> Grid[Opponents and roster]
    Grid --> Brief[Stage briefing]
    Brief --> Race[Countdown and race]
    Race --> Mode{Practice?}
    Mode -->|Yes| Times[Completion and time]
    Mode -->|No| Result[Stage points and totals]
    Times --> More{More stages?}
    Result --> More
    More -->|Yes| Brief
    More -->|No| End[Practice summary or final standings]
    End -->|Rematch| Brief
    End -->|Collections| Tracks
    End -->|Main menu| Menu
```

**First playable milestone.** Complete two distinct circuits from a clean launch, preserve one roster between them and return to the menu. Check four people without bots first to exercise simultaneous input with the four designed drivers. Expand to eight unique participants when the roster permits.

**What players learn.** Car selection changes handling. Driver selection changes a once-per-stage ability. Track boxes grant temporary items. There is no permanent vehicle progression, price or upgrade tree. Car, driver and seat remain separate identities.

**Scope.** The two-stage local release is the first validation target. The nine-track atlas is proposed content. Network play remains a later design study. The current native menu bypasses setup and requests one map directly.

Follow [Screen navigation and input ownership](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Navigation), [Local players, garage and grid rules](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Garage), [Collections and track atlas](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Tracks), [Grid, driving, checkpoints and AI](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Race-Flow), [Driver charges, pickups and boost](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Abilities), [Results, practice and rematches](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Scoring) and [Pause, settings and recovery](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Pause-Settings).

**Related issues**  [#1](https://github.com/Ruben-Avagyan/Vehicle-game/issues/1), [#2](https://github.com/Ruben-Avagyan/Vehicle-game/issues/2), [#3](https://github.com/Ruben-Avagyan/Vehicle-game/issues/3), [#4](https://github.com/Ruben-Avagyan/Vehicle-game/issues/4), [#5](https://github.com/Ruben-Avagyan/Vehicle-game/issues/5), [#6](https://github.com/Ruben-Avagyan/Vehicle-game/issues/6), [#7](https://github.com/Ruben-Avagyan/Vehicle-game/issues/7), [#8](https://github.com/Ruben-Avagyan/Vehicle-game/issues/8), [#9](https://github.com/Ruben-Avagyan/Vehicle-game/issues/9)

---

[All pages](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  ·  [Screen navigation and input ownership →](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Navigation)
