# Sprinkler Distribution

**C# and Revit API · WPF and MVVM · Separated geometry core and Revit backend**

## Overview

A Revit MEP automation graduation project that distributes sprinkler instances within supported rectangular spaces and rooms through a WPF interface.

Individual KAITECH BIM Application Development graduation project.

## What It Does

- Lists eligible local spaces, with local/linked rooms used as fallback in the active plan context.
- Validates rectangular boundaries, including oriented rectangular frames.
- Lets the user choose spatial rows, a loaded sprinkler type, a course hazard profile and a ceiling/elevation mode.
- Computes a centred rectangular grid under the implemented spacing, area and wall-distance constraints.
- Handles supported local/linked ceiling references, family hosting and overlap checks.
- Reports planned and created counts per space, rolling back an affected space when placement verification fails.

## How It Works

1. Open the add-in in a suitable level-based plan and inspect the spatial catalogue.
2. Select eligible rectangles, the sprinkler type and distribution settings.
3. Choose automatic ceiling handling or an appropriate manual elevation mode.
4. Run distribution and review per-space statuses and the placed instances.

## Technical Highlights

- C# and Revit API
- WPF and MVVM
- Separated geometry core and Revit backend
- Linked-model transforms
- Per-space transactions

## Scope and Limitations

- Supports validated rectangular boundaries and compatible loaded families; it is not a general arbitrary-room solver.
- Hazard profiles are course-summary values. Hydraulic calculation, hazard classification and regulatory certification are not implemented.
- The tool places sprinklers; it does not generate a connected pipe network or solve general obstruction-aware design.

**Model or data impact:** Creates sprinkler instances in the host model with per-space transaction boundaries and placement checks.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
