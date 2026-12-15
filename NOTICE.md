# coordtxl notice

`coordtxl` is an astronomical coordinate conversion library. Its Java source is translated to TypeScript and JavaScript with [JSweet](https://www.jsweet.org/), for use in web browsers and node.js.

It was created in 2023 by the CASA Visualization Team at the National Radio Astronomy Observatory (NRAO), from the coordinates package (`jsky.coords`) of [JSky](https://jsky.sourceforge.net/) version 3.0, plus one utility class (`jsky.util.StringUtil`). The JSky sources were copied into this repository, renamed from `jsky.*` to `coordtxl.*`, and adapted so that JSweet can translate them. In particular, `java.awt.geom.Point2D` was replaced by `coordtxl.geom.Point2D`, and Swing listener code was removed. NRAO added a keyword-map provider (`MapKeywordProvider`), a FITS header class (`fits.Header`) and an optional `nom.tam.fits` adapter.

## License

`coordtxl` is distributed under the GNU General Public License, version 2 (see [`LICENSE`](LICENSE)). This is the license under which JSky is distributed.

Individual files keep the copyright notices and license statements of their original authors. Those notices are preserved unchanged in the source files.

## Copyright holders and contributors

`coordtxl` contains code from the following sources. [`PROVENANCE.md`](PROVENANCE.md) lists each file.

- **Associated Universities, Inc. (AUI) / NRAO:** the adaptations and new classes made for `coordtxl` (2023). Also the WCS projection routines in `worldpos`, which come from Classic AIPS (Copyright (C) 1994 AUI) and are distributed under the GNU Library General Public License, version 2 or later.
- **European Southern Observatory (ESO):** JSky classes written by Allan Brighton for the ESO Archive (1999), some of them Java translations of C routines by Francois Ochsenbein (ESO-IPG).
- **Association of Universities for Research in Astronomy, Inc. (AURA), Gemini Telescopes Project:** JSky classes written by Allan Brighton for the Gemini Observatory Control System (2000–2003).
- **NASA Goddard Space Flight Center, Code 588:** the Java translation of parts of the WCSTools library (1998), made for the Scientist's Expert Assistant (SEA) project and contributed to JSky.
- **Smithsonian Astrophysical Observatory (SAO):** the WCSTools C library by Doug Mink (now Jessica Mink), from which `WCSTransform`, `wcscon`, `platepos` and `slasubs` were translated. `WCSTransform` carries SAO's 1996 notice: "You may do anything you like with this file except remove this copyright."
- **Starlink Project (Rutherford Appleton Laboratory) and AURA:** a few SLALIB positional-astronomy routines by Patrick Wallace, in `slasubs`.

## Third-party software

The JavaScript built from `src/main` (the npm package `coordtxl`) contains no third-party code beyond the sources listed above. The optional `coordtxl-nomtam` Java jar calls the [nom-tam-fits](https://github.com/nom-tam-fits/nom-tam-fits) library, but does not include it.

## Acknowledgments

`coordtxl` exists because of the work of Allan Brighton (JSky), Doug Mink / Jessica Mink (WCSTools), Patrick Wallace (SLALIB), Francois Ochsenbein, Bill Cotton and Don Wells (Classic AIPS projections), and the NASA GSFC SEA team, and of the institutions that supported them: ESO, Gemini/AURA, SAO, NASA, Starlink/RAL and NRAO/AUI.
