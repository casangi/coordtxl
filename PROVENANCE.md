# coordtxl source provenance

This file records where each `coordtxl` source file came from, and the copyright notices and license statements it carries. Paths are relative to `src/`. "JSky 3.0" means `jsky.coords` and `jsky.util` as distributed in JSky 3.0, whose CVS `$Id` revisions are dated 2009. Those `$Id` lines are kept in the `coordtxl` files.

[`NOTICE.md`](NOTICE.md) has the summary. The repository as a whole is distributed under the GNU General Public License, version 2 ([`LICENSE`](LICENSE)).

## How the JSky sources were brought in

The JSky 3.0 files were copied into this repository in its first commit (June 2023); nothing is fetched at build time. In every JSky-derived file, JSky 3.0's original header comment is kept unchanged. Below it, just above the `package` statement, a "Modified for coordtxl by Associated Universities, Inc. (NRAO)" comment states what was changed in that file and when. The changes NRAO made are:

- package renamed `jsky.*` → `coordtxl.*`;
- `java.awt.geom.Point2D` replaced by `coordtxl.geom.Point2D`;
- Swing and AWT dependencies removed;
- changes in `DMS`, `HMS`, `WorldCoords`, `ImageCoords`, `WCSTransform`, `wcscon`, `platepos`, `worldpos`, `slasubs`, `CoordinateConverter` and `WorldCoordinateConverter` mostly to adapt them for translation to TypeScript by JSweet;
- "Portions of this file Copyright (C) 2023 Associated Universities, Inc." added to `DMS` and `HMS`;
- in 2026, `WCSTransform` changed to read the projection code in `CTYPE` after the run of `-` that follows the axis name, so that headers such as `RA---SIN` are recognized.

## Files from JSky 3.0

### ESO Archive (Allan Brighton, 1999)

These files are headed "ESO Archive". They carry no separate copyright line or license statement, and are distributed as part of JSky.

| File | Origin |
|---|---|
| `main/java/coordtxl/coords/Coordinates.java` | Brighton, 1999 |
| `main/java/coordtxl/coords/CoordinateRadius.java` | Brighton, 1999 |
| `main/java/coordtxl/coords/ImageCoords.java` | Brighton, 1999, based on a C++ version |
| `main/java/coordtxl/coords/WorldCoordinates.java` | Brighton, 1999, based on a C++ version |
| `main/java/coordtxl/coords/WorldCoords.java` | Brighton, 1999, based on a C++ version |
| `main/java/coordtxl/coords/Cotr.java` | Brighton, 1999, port of `cotr.c` by Francois Ochsenbein (ESO-IPG) |
| `main/java/coordtxl/coords/JPrec.java` | Brighton, 1999, port of `jprec.c` by Francois Ochsenbein (ESO-IPG) |
| `main/java/coordtxl/coords/Trigod.java` | Brighton, 1999, port of `trigo.c` by Francois Ochsenbein (ESO-IPG) |
| `main/java/coordtxl/util/StringUtil.java` | Brighton, 1999 |

### Allan Brighton, no institutional header

| File | Notes |
|---|---|
| `main/java/coordtxl/coords/CoordinateConverter.java` | interface; `$Id` and author only |
| `main/java/coordtxl/coords/WorldCoordinateConverter.java` | interface; `$Id` and author only |
| `main/java/coordtxl/coords/DMS.java` | Gemini Observatory Control System class. JSky 2.x versions were headed "Copyright 2000 Association for Universities for Research in Astronomy, Inc., Observatory Control System, Gemini Telescopes Project"; the JSky 3.0 version has no copyright line. NRAO portions: Copyright (C) 2023 AUI. |
| `main/java/coordtxl/coords/HMS.java` | as for `DMS.java` |

### Gemini Telescopes Project (AURA)

Headed "Copyright *year* Association for Universities for Research in Astronomy, Inc., Observatory Control System, Gemini Telescopes Project." AURA also distributes `jsky.coords` classes from the Gemini OCS under a BSD 3-Clause license (<https://github.com/gemini-hlsw/ocs>).

| File | Year |
|---|---|
| `main/java/coordtxl/coords/NamedCoordinates.java` | 2001 |
| `main/java/coordtxl/coords/WCSKeywordProvider.java` | 2002 |
| `main/java/coordtxl/coords/SiteDesc.java` | 2003 |
| `main/java/coordtxl/coords/TargetDesc.java` | 2003 |

### NASA GSFC Scientist's Expert Assistant ports of WCSTools

These start with a NASA "File Prolog": "This code was developed by NASA, Goddard Space Flight Center, Code 588 for the Scientist's Expert Assistant (SEA) project", followed by a warranty disclaimer. They are Java translations, made in 1998, of C files from the WCSTools library by Doug Mink (Smithsonian Astrophysical Observatory). The SEA project contributed this code to JSky. Current WCSTools releases distribute the corresponding C files under the GNU Lesser General Public License, version 2.1 or later (<http://tdc-www.harvard.edu/software/wcstools/>).

| File | Translated from | Notices in the file |
|---|---|---|
| `main/java/coordtxl/coords/WCSTransform.java` | WCSTools `libwcs/wcs.c` (J. Jones, GSFC Code 588, 1998) | "Copyright: 1996 Smithsonian Astrophysical Observatory. You may do anything you like with this file except remove this copyright. The Smithsonian Astrophysical Observatory makes no representations about the suitability of this software for any purpose. It is provided "as is" without express or implied warranty." |
| `main/java/coordtxl/coords/wcscon.java` | WCSTools `libwcs/wcscon.c` (Mink, 1997) | "Based on Starlink subroutines by Patrick Wallace" |
| `main/java/coordtxl/coords/platepos.java` | WCSTools `libwcs/platepos.c` (Mink, 1996), based on GETIMAGE by J. Doggett | none beyond authorship |
| `main/java/coordtxl/coords/worldpos.java` | WCSTools `libwcs/worldpos.c`: WCS algorithms from Classic AIPS (Bill Cotton, Don Wells, NRAO), with additions by Mink | "Copyright (C) 1994 Associated Universities, Inc. Washington DC, USA", GNU Library General Public License, version 2 or later |
| `main/java/coordtxl/coords/slasubs.java` | WCSTools `libwcs/slasubs.c`: Starlink SLALIB routines by Patrick Wallace | "Starlink subroutines by Patrick Wallace". The routine `slDVTP` carries "Copyright (C) 1996 Rutherford Appleton Laboratory; Copyright (C) 1995 Association of Universities for Research in Astronomy Inc." |

The SLALIB routines in `slasubs.java` are `slaDcs2c`, `slaDmxv`, `slaDcc2s`, `slaDranrm` and `slaDeuler`, all called by `wcscon`, plus `slDE2H` and `slDVTP`. The last two were added in the Java translation, are not in WCSTools' `slasubs.c`, and are not called by any `coordtxl` code.

## Files written for coordtxl (NRAO, 2023)

| File | Notices in the file |
|---|---|
| `main/java/coordtxl/coords/MapKeywordProvider.java` | Copyright (C) 2023 AUI; GNU Library General Public License, version 2 or later |
| `main/java/coordtxl/geom/Point2D.java` | Copyright (C) 2023 AUI; GNU Library General Public License, version 2 or later |
| `main/java/coordtxl/fits/Header.java` | Copyright (C) 2023 AUI; GNU Library General Public License, version 2 or later |
| `main/typescript/coordtxl/coordtxl.ts` | Copyright (C) 2023 AUI; GNU Library General Public License, version 2 or later (TypeScript entry point: exports `Point2D`, `MapKeywordProvider`, `WCSTransform`, `WorldCoords`) |
| `nomtam/java/coordtxl/coords/NomTamWCSTransform.java` | Copyright (C) 2023 AUI; GNU Library General Public License, version 2 or later (optional adapter for nom-tam-fits; built into the separate `coordtxl-nomtam` jar) |
| `test/**` | none (tests and test data; not part of the built library) |

## What the JavaScript package contains

The npm package is built from every Java file under `main/java`, plus `main/typescript/coordtxl/coordtxl.ts`. Its entry point exports `Point2D`, `MapKeywordProvider`, `WCSTransform` and `WorldCoords`; the other classes are included because these four use them. Interfaces such as `Coordinates`, `WorldCoordinates`, `CoordinateConverter`, `WorldCoordinateConverter` and `WCSKeywordProvider` have no runtime form in JavaScript.

## Upstream sources

- JSky: <https://jsky.sourceforge.net/>, distributed under the GNU General Public License, version 2 (<https://sourceforge.net/projects/jsky/>)
- WCSTools: <http://tdc-www.harvard.edu/software/wcstools/>; version history at <https://github.com/olebole/wcstools>
- Gemini OCS (AURA): <https://github.com/gemini-hlsw/ocs>
- SLALIB: Starlink Project, <https://github.com/Starlink/starlink>
