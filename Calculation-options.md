## viewMaps
This module plots orientation maps, pole figures, IPF and ODF section.

Options:
* **'doRgnMap'** mark region on full map
* **'doOriMap'** plot orientation maps for X, Y and Z direction
* **'doPoleMap'** plot pole figure
* **'doODF'** calculate ODF plot ipdf and ODF section phi2 = 45*degree
    *  **'calcKernel'** calculate kernel else use kernel('de la Vallee Poussin','HALFWIDTH',6*degree);

**'doODF'** – change sample symmetry to '222'.

### viewProps
Plot map and histogram for properties like image quality (IQ), (CI), etc.

### viewPhases
Plot phases map and polefigures for each phases.

### viewGrains
View information about grain structure of EBSD. The grain detection is needed.

Grains maps
* doGrainsMap
* doGrainsMapAll
* doGrainsMapLrg

Boundary map
* doBndHighOnly
* doBndHighAngle
* doBndKOG
* doBndKOGPkg
* doBndKOGBain
* doBndIntFull
* doBndInt
* doBndExtRange
* doBndAllRange
* doBndAngle

Misoreintation distribution
* doHistMis2Mean
* doHistAllBndMis
* doHistAllBndMisSmall
* doHistMis
* doHistMeanMis
* doHistMeanMisSmall
* doHistNearKOG
* doHistNearKOGAll

Others
* doPlotKAM
* doPlotTwin

### viewOR

### viewSizes

### viewParent