# Sprinkler Distribution

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2018–2027](https://img.shields.io/badge/Revit%20API-2018%E2%80%932027-186BFF?style=flat-square)
![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-5C2D91?style=flat-square)
![Core tests 16/16](https://img.shields.io/badge/core%20tests-16%2F16%20passing-2EA043?style=flat-square)

Places sprinklers in rectangular Spaces or Rooms using the smallest centered grid that meets area, spacing and wall-distance limits.

*Individual project. KAITECH BIM Application Development graduation project. Built for Revit 2018–2027, tested in 2024–2027.*

![Running the distribution in Revit: 46 sprinklers placed in 8 spaces in one click](evidence/screenshots/sprinkler-demo.gif)

**[▶ Watch the full 2-minute walkthrough on YouTube](https://youtu.be/dlzocJSIecM)**: the options, the three hazard profiles, a 46-sprinkler run, the no-ceiling fallback, a repeated run, the installer and the tests.

**[Read the full case study](https://ahmed20abozaid24-sudo.github.io/sprinkler-distribution/)** on the portfolio website.

*Short version: [30-second demo clip](evidence/demo/sprinkler-demo.mp4).*

## The problem

Placing sprinklers by hand, room by room, is slow, and every room has to be checked for coverage area, spacing and distance to walls.

## What it does

- Reads the Spaces of the active plan, with local and linked Rooms as a fallback.
- Validates that each boundary is a true rectangle, including rotated ones.
- Lets the user choose the spaces, a loaded sprinkler type, a light, ordinary or extra hazard profile, and automatic ceiling detection or a manual elevation.
- Finds the grid with the fewest sprinklers that satisfies every limit.
- Flags a space with no ceiling above it for review instead of guessing an elevation.
- Refuses a point that already has a sprinkler, so a repeated run does not stack duplicates.
- Reports planned and created counts for each space.

![Sprinkler Distribution window with spaces, sprinkler type and hazard profile](evidence/screenshots/sprinkler-window.png)

## Result

![Ceiling plan before and after the distribution](evidence/screenshots/sprinkler-before-after.png)

One run placed 46 ceiling-hosted sprinklers in 8 spaces. Hall 109 has no ceiling above it, so it was flagged and then filled with 8 level-based sprinklers at a manual elevation (see [No ceiling above the space](#no-ceiling-above-the-space)).

The rotated Server Room gets a grid along its own axes. The curved Reception is not a rectangle, so it is listed but cannot be selected.

![Close-up of the rotated Server Room with its own grid](evidence/screenshots/sprinkler-result-detail.png)

## Hazard profiles

| Profile | Max area per sprinkler | Spacing | Distance to wall |
|---|---|---|---|
| Light | 18.6 m² | 1.8 – 4.6 m | 0.10 – 2.3 m |
| Ordinary | 12.1 m² | 1.8 – 4.6 m | 0.10 – 2.3 m |
| Extra | 8.4 m² | 1.8 – 3.7 m | 0.10 – 1.85 m |

The same hall (17.30 × 6.00 m) with each profile:

![Hall 109 with light, ordinary and extra hazard: 8, 10 and 14 sprinklers](evidence/screenshots/sprinkler-hazards.png)

## Worked example: Office 101

Office 101 is 9.80 × 5.59 m. With the light hazard profile the add-in places a 3 × 2 grid, 6 sprinklers:

| | Along 9.80 m | Along 5.59 m | Limit |
|---|---|---|---|
| Spacing | 9.80 / 3 = 3.267 m | 5.59 / 2 = 2.795 m | 1.8 – 4.6 m |
| Distance to wall | 1.633 m | 1.398 m | 0.10 – 2.3 m |
| Area per sprinkler | 3.267 × 2.795 = 9.13 m² | | 18.6 m² |

Every smaller grid breaks a limit: two columns put 4.90 m between sprinklers, and one row leaves 2.795 m to the wall.

![Office 101 with the 3 by 2 grid and its dimensions](evidence/screenshots/sprinkler-worked-example.png)

## Spaces it will not guess about

### Not a rectangle

Curved or irregular spaces stay in the list for reference, but they cannot be selected. The row tooltip gives the reason.

![Locked rows with the reason shown in a tooltip](evidence/screenshots/sprinkler-rejected-spaces.png)

### No ceiling above the space

Automatic placement needs a horizontal ceiling above every calculated point. When there is none, the space is flagged and nothing is placed. A manual elevation works only with a level-based family, so a ceiling-hosted family is blocked with a clear message.

![Four steps: flagged, blocked, switch family, placed at 3.5 m](evidence/screenshots/sprinkler-ceiling-fallback.png)

### A second run

Running the same spaces again creates nothing, and the status says why for each space.

![Second run: 0 sprinklers created, no duplicates](evidence/screenshots/sprinkler-no-duplicates.png)

## Installer

One setup for Revit 2024 to 2027. It installs for the current Windows account without administrator rights, uses each Revit version's own .NET runtime, and refuses to run while Revit is open.

![Setup window before and after installing](evidence/screenshots/sprinkler-installer.png)

## Light and dark themes

The window follows the Windows app theme, or can be set to Light or Dark.

![The window in light and dark themes](evidence/screenshots/sprinkler-themes.png)

## How it works

```mermaid
flowchart LR
    A["Read spaces<br/>and boundaries"] --> B["Validate<br/>the rectangle"]
    B --> C["Hazard limits and<br/>smallest centered grid"]
    C --> D["Ceiling or<br/>manual elevation"]
    D --> E["Skip occupied points,<br/>then place"]
```

## How it is built

- The WPF window talks to Revit only through an `IDistributionBackend` interface.
- The grid calculation has no Revit API types, so it can be tested outside Revit.
- Every space is resolved before the model is changed. Each space then runs in its own transaction inside one transaction group, so a failed space rolls back alone.
- After placement, the actual position of each instance is compared with the planned point.

## How it is tested

The grid calculation and the rectangle validators have their own console test runner: 16 test groups and 42,922 assertions. One group compares the result with an independent brute-force search for 12,288 room sizes across the three hazard profiles.

![Console test run with 16 of 16 groups passing](evidence/screenshots/sprinkler-tests.png)

## Revit API used

Spaces and Rooms, `RevitLinkInstance` and link transforms, ceilings, `FamilyPlacementType`, hosted and level-based family placement, `TransactionGroup`, `IFailuresPreprocessor`.

## Limits

- Rectangular spaces only, with compatible loaded families.
- Hazard values are the course profiles. There is no hydraulic calculation, pipe network or code certification.
- It does not check general obstructions.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · BIM Developer · [Portfolio](https://ahmed20abozaid24-sudo.github.io/) · Project documentation only. Source code is not included.
