<h1 align="center">Revit LT 2026 - BIM Modeling Software on Windows 10/11</h1>

<p align="center"><i>Revit LT 2026 is Autodesk's entry-level building information modeling program for small architecture practices, interior designers, and home design workflows. It builds a single coordinated 3D model that drives plans, sections, schedules, and sheets, without the multi-discipline tooling of the full Revit product.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Revit LT 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://vandanakaminski764.github.io/revit-lt-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Revit LT 2026

Revit LT 2026 is a building information modeling application from Autodesk made for architects and designers who need a single coordinated model rather than a pile of separate drawings. It differs from full Revit mainly in scope: it leaves out worksharing, MEP and structural analysis, and in-product rendering, so the model stays in one person's hands and the price and learning curve stay lower.

It was built for the daily reality of a small studio or a self-builder working through a house design, where the drawing set has to stay consistent as the design changes. On Windows it reads and writes the native RVT format, imports point clouds from laser scans, brings in CAD files from consultants, and exports to IFC so the model can travel to other BIM tools. It installs alongside AutoCAD, SketchUp, or a rendering package, and those programs typically handle the tasks Revit LT leaves out.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1809 or later) | Windows 11 64-bit, current release |
| CPU | 2.5 GHz quad-core Intel or AMD | 3.0 GHz or faster, 6 cores or more |
| RAM | 8 GB | 16 GB or more for larger models |
| GPU | 4 GB VRAM, DirectX 11 capable | 8 GB VRAM, DirectX 12 capable |
| Storage | 30 GB free space on an SSD | 100 GB free on an NVMe SSD |
| Point clouds | 8 GB RAM for small scan imports | 32 GB RAM for full-building scans |

## What It Does

* Builds a single 3D model in which walls, floors, roofs, doors, and windows remain linked, so a change in one view updates every plan, section, and elevation.
* Places parametric families from a bundled library of doors, windows, furniture, and fixtures, and lets you edit their dimensions and materials inside the project.
* Generates schedules that count rooms, doors, windows, and materials straight from the model and refresh as the design changes.
* Lays out drawing sheets, places views and annotations on them, and prints or exports the set as PDF.
* Imports point cloud scans from laser scanners and reality capture apps, so an existing building can be modeled against measured geometry.
* Exports the model to IFC for handoff to other BIM software, and imports DWG and DXF files from consultants and surveyors.
* Renders still views with the built-in Autodesk Raytracer engine and can send a model to cloud rendering for a finished image.

## Why It's Useful

The usual way a small project gets drawn is a set of separate 2D files, and the moment a wall moves, half of them are wrong. Revit LT solves that by keeping one model as the source of truth: change a window size and the plan, the schedule, and the elevation all follow. For a studio that cannot afford a drawing set going out with mismatched dimensions, that alone is worth the switch.

Point cloud import matters for anyone working on an existing building. Measuring a renovation by hand and then rebuilding it in CAD is slow and error-prone; pulling a scan into the model and tracing walls against it cuts hours and removes guesswork. IFC export matters for the other end of the job, when the model has to go to an engineer or a visualization artist who does not run Revit.

It is also the cheaper and simpler way into BIM if the full suite is overkill. A home designer or interior architect rarely needs worksharing across a team of twenty, and Revit LT removes that complexity while keeping the family library, schedules, and sheet setup that make the model useful.

## Getting Started

1. Download the installer from your Autodesk account, run it, and sign in with your Autodesk ID when the setup wizard asks for licensing.
2. Launch Revit LT 2026 and, on the Recent Files screen, choose New under Models to start from the bundled architectural template.
3. Open Manage > Project Units and set length to the unit you draw in, such as millimeters or feet and inches, before placing anything.
4. Pick Wall on the Architecture tab, choose a basic wall type, and draw a closed rectangle in the Level 1 plan to form your first room.
5. Switch to a 3D view to confirm the walls appear at the right height, then save the project as an RVT file.

## Common Tasks

**Set up levels and grids before drawing.** Open the Architecture tab, use Level to add floor heights, and use Grid to lay out column lines in a plan view. Everything drawn afterwards snaps to these references, so it pays to do it first.

**Place a door or window from the family library.** Switch to Architecture > Door or Window, open the Type Selector, and pick a family such as Single-Flush. Click a wall in plan view and the opening cuts itself into the wall automatically.

**Add a point cloud to a renovation model.** Go to Insert > Point Cloud, link the scan file, and use the crop box to isolate the area you need. Trace walls over the scan in a plan view to build the existing conditions.

**Export a sheet set as PDF.** Open the Sheets branch of the Project Browser, right-click the sheet set, and choose Export > PDF. Select the sheets you want and confirm the output folder.

## FAQ

### Can Revit LT 2026 open files made in full Revit?
Yes. It reads RVT files saved by the full Revit product, but it cannot use worksharing, so files with central models and local copies need to be detached before opening. Features outside its scope, such as MEP systems, will show but not edit.

### Does Revit LT 2026 support add-ins and the API?
No. The LT edition does not load third-party add-ins and does not expose the Revit API, so plugins written for full Revit will not run. Macros and Dynamo scripts that depend on the API are likewise unavailable.

### How does Revit LT handle cloud rendering?
It can send a 3D view to Autodesk's cloud rendering service and receive a finished image back, provided your subscription includes cloud credits. Local raytraced stills are also available for quick previews.

### Can I collaborate with consultants who use full Revit?
You can share the model by exporting to IFC or by sending a detached RVT file, and they can return changes the same way. Live worksharing between Revit LT and full Revit is not supported.

## Notes

Revit and Autodesk are trademarks of Autodesk, Inc. This page describes Revit LT 2026 as published by Autodesk and is not affiliated with or endorsed by the company. Feature availability and system requirements follow Autodesk's published documentation for the 2026 release.