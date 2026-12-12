<h1 align="center">Lightwright - Lighting Documentation Software on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat" alt="Version 2026"></p>

<p align="center"><i>Lightwright - fixture schedules, lighting paperwork, USITT ASCII, data exchange</i></p>

<p align="center"><img src="./assets/cover.png" alt="Lightwright on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Grab the Installer</h2>

<p align="center">
  <a href="https://ikennamitchell1709.github.io/lightwright/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Lightwright

Lightwright is lighting documentation software from John McKernon Software for Windows desktop systems. It builds fixture schedules, color lists, and shop paperwork for theatre, film, and event lighting, and exchanges data with console and CAD tools.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU / Network | 1280x720 display | 1920x1080 display, network share for shared files |
| Storage | 500 MB free space | 1 GB free space, SSD |
| Product-specific | Lightwright 6 license and show file | Current Lightwright 6 build with console import tested |

## Recipes

### Recipe 1: Import a console patch into a new show file

Bring an existing console patch into Lightwright instead of retyping addresses.

1. Open Lightwright and choose File > New to create a blank show file.
2. Go to File > Import and pick your console format (for example ETC ASCII or Strand Showfile).
3. Select the patch or show file exported from the console and confirm the import options.
4. Review the Fixture List for unmapped channels and fix any gaps in the Patch window.

**Gotcha:** Console exports often carry position and dimmer data in separate blocks, so check that both landed before saving.

### Recipe 2: Generate a fixture schedule for the shop

Produce a printed schedule the shop crew can build from.

1. Open the show file and switch to the Worksheet view.
2. Choose the Fixture Schedule report from the report menu.
3. Set sort order by position, then by unit number.
4. Use File > Print or Export to PDF and hand off the PDF to the shop.

**Gotcha:** Units without an assigned position drop to the bottom of the sort, so assign positions first.

### Recipe 3: Export USITT ASCII for a console

Send patch and channel data to a lighting console in USITT ASCII format.

1. Confirm every fixture has a valid channel, address, and fixture type in the Patch window.
2. Choose File > Export and select USITT ASCII (.asc).
3. Pick the export range (all dimmers or selected channels) and confirm.
4. Load the .asc file on the console and verify a few addresses against the Lightwright patch.
​
**Gotcha:** Unknown fixture types export as generic dimmers, so map them in the fixture library before exporting.

### Recipe 4: Build a color list sorted by gel number

Create a gel cut list for the electrics crew.

1. Open the Color List report from the report menu.
2. Group entries by manufacturer and gel number.
3. Add quantity columns so the crew knows how many sheets to cut.
4. Export to PDF or print the list for load-in.

**Gotcha:** Custom color names that are not in the gel library will not group with standard numbers.

### Recipe 5: Merge a revised patch from another designer
​
Fold an updated patch from a collaborator into your working file.
​
1. Save a backup of your current show file first.
2. Choose File > Merge and select the revised Lightwright file.
3. Review the merge preview for conflicting unit numbers and choose which side wins.
4. Re-run your fixture schedule to confirm counts match the merged patch.

**Gotcha:** Merging overwrites notes and focus data on matched units unless you explicitly keep the original values.

### Recipe 6: Check for address conflicts before tech

Catch duplicate DMX addresses before they cause problems at the console.

1. Open the Patch window and switch to the address view.
2. Run the conflict check from the Tools menu.
3. Review each flagged duplicate and reassign addresses in the patch grid.
4. Re-run the check until zero conflicts remain, then export a fresh USITT ASCII file.
​
**Gotcha:** Conflicts across universes look identical to real duplicates if the universe column is hidden.

## FAQ

### Can Lightwright share a show file across multiple computers?

Yes. Place the show file on a network share and open it from each workstation, but only one person should edit at a time to avoid overwriting changes.

### Does Lightwright exchange data with Vectorworks or AutoCAD?

Lightwright imports and exports lighting data used by CAD workflows, including USITT ASCII and tabular formats that CAD lighting plugins consume. Check that field mapping matches before relying on a round trip.

### How do I update my fixture library with new models?

Use the fixture library manager from the Tools menu to add or edit fixture types, or import a library file supplied by the manufacturer or another designer.

### What file format should I use to archive a show?

Keep the native Lightwright show file as the master archive, and export a PDF of the paperwork alongside it so the documentation remains readable without the application.

## Notes

Lightwright is a product of John McKernon Software. Windows is a trademark of Microsoft Corporation. Console names, CAD applications, and gel manufacturers mentioned here belong to their respective owners. Confirm version-specific behavior against the Lightwright documentation for your build.

<!-- m:8f86207ad6 -->
