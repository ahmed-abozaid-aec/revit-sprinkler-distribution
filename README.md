# Sprinkler Distribution

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2018–2027](https://img.shields.io/badge/Revit%20API-2018%E2%80%932027-186BFF?style=flat-square)
![WPF / MVVM](https://img.shields.io/badge/WPF-MVVM-5C2D91?style=flat-square)
![Core tests 16/16](https://img.shields.io/badge/core%20tests-16%2F16%20passing-2EA043?style=flat-square)

Places sprinklers in rectangular Spaces or Rooms using the smallest centered grid that meets area, spacing and wall-distance limits.

*Individual project. KAITECH BIM Application Development graduation project. Built for Revit 2018–2027, tested in 2024–2027.*

![Running the distribution in Revit: 46 sprinklers placed in 8 spaces in one click](evidence/screenshots/sprinkler-demo.gif)

*[Watch the 30-second demo](evidence/demo/sprinkler-demo.mp4): opening the add-in, the distribution, the three hazard profiles, the manual-elevation fallback and a repeated run with no duplicates.*

## The problem

Placing sprinklers by hand, room by room, is slow, and every room has to be checked for coverage area, spacing and distance to walls.

## What it does

- Reads the Spaces of the active plan, with local and linked Rooms as a fallback.
- Validates that each boundary is a true rectangle, including rotated ones.
- Lets the user choose the spaces, a loaded sprinkler type, a light, ordinary or extra hazard profile, and automatic ceiling detection or a manual elevation.
- Finds the grid with the fewest sprinklers that satisfies every limit.
- Refuses a point that already has a sprinkler, so a repeated run does not stack duplicates.
- Reports planned and created counts for each space.

![Sprinkler Distribution window with spaces, sprinkler type and hazard profile](evidence/screenshots/sprinkler-window.png)

## Result

![Ceiling plan before and after the distribution](evidence/screenshots/sprinkler-before-after.png)

The rotated Server Room gets a grid along its own axes. The curved Reception is not a rectangle, so it is listed but cannot be selected.

![Close-up of the placed sprinklers](evidence/screenshots/sprinkler-result-detail.png)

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

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation only. Source code is not included.
