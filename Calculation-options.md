All calculation combine by group in module: Maps, Props, Phases, Grains, OR, Sizes, Parent. You may call it from script usinf tasklist (set jobs and jobs parameters).

On this page collect all jobs for detail information see corresponding page.

To call module from script add `'do\*\*\*', params` to 'tasklist' variables, where \*\*\* is the module, 'params' is parameters of jobs (0, 1, options or subjobs).

### Module - Maps
This module plots orientation maps, pole figures, IPF and ODF section.

Subjobs list:
* doRgnMap
* doOriMap
* doPoleMap
* doODF

### Module - Props (Properties)
Plot map and histogram for properties like image quality (IQ), (CI), etc.

### Module - Phases
Plot phases map and polefigures for each phases.

### Module - Grains
View information about grain structure of EBSD. The grain detection is needed.

Job list:    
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

### Module - OR (Orientation relation)
Find optimal orientation relationship from stell sample after polymorphic transformation

### Module - Sizes
Determine size of grains

### Module - Parent
Determine prior austenite grains map