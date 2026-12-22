# Maintaining the handbook with Codex

[Offroad](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  /  Production and QA  ·  **Contributor guide**

## Before a change

Read the issue, affected page and current branch. Open linked headers, implementations and configuration before relying on a prior snapshot. For content, identify the assigned design board. Respect explicit project decisions, including duplicate cars, unique drivers and independent item and driver state. If a new asset would change an approved design, document the proposed change and obtain the design decision first.

## Change checklist

| If a change affects | Update together |
| --- | --- |
| Native symbol or delegate | Declaration comment, [Native API and inheritance](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/API-Reference), class page, lifecycle or ownership diagram, relevant tests |
| Menu or command | Actual and target transitions, widget bindings, focus restoration, [UX reference gallery · 44 boards](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/UX-Atlas) and issue |
| Vehicle or character | Catalog entry, design revision, sheet, gameplay test, asset path and approval state |
| Scoring or progression | [Series data and map travel](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Session-State), [Results, practice and rematches](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Scoring), worked example and regression cases |
| Maps, plugin or build | [Build and run VehicleGame](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Getting-Started), [Maps, configuration and startup](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Startup), cook list and [Packaged build and reviewer guide](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Release) |
| UX or game decision | Affected page, source board or issue, remaining uncertainty and [Documentation history and scope](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Changelog) |

## Review and publication

Use an isolated branch. Record the baseline commit and distinguish a reviewed declaration from behavior verified in a packaged build. Keep GitHub Issues as the task tracker. Store decisions and interfaces in the corresponding handbook page. Update the evidence link to the new reviewed revision when behavior changes.

Run the documentation check described in the repository's `Docs/README.md`. Verify navigation, rendered diagrams and image links. Review the page diff before updating the separate Wiki. Coordinate any direct Wiki edits back into the Markdown source first. The publishing helper requires an explicit push option. There is no background synchronization.

## Suggested implementation request

> Review the linked issue and cited design board. Inspect the current declarations and call sites. Implement only the requested behavior. Preserve existing asset names and compatibility unless a migration is part of the task. Document the caller contract, update the appropriate handbook page and report the checks run, including anything that still needs the editor.

Keep build logs and credentials out of public documentation. Do not mark a task complete solely because its page exists.

---

[← Roadmap and issue index](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Roadmap)  ·  [All pages](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Home)  ·  [Documentation history and scope →](https://github.com/Ruben-Avagyan/Vehicle-game/wiki/Changelog)
