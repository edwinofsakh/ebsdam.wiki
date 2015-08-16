All calculation combine by group in files: viewMaps, viewProps, viewPhases, viewGrains, viewOR, viewSizes, viewParent. You may call it from script usinf tasklist (set jobs and jobs parameters).

On this page collect all jobs for detail information see corresponding page.

### viewMaps
This module plots orientation maps, pole figures, IPF and ODF section.
To call this module from script add "'doMaps', varMaps" to tasklist. In 'varMaps' define subjobs, for example: `varMaps = {'dOriMap' ,1, 'doPoleMap', 1}.

Subjobs list:
* 'doRgnMap'
* 'doOriMap'
* 'doPoleMap'
* 'doODF'

### viewProps - 'doProps'
Plot map and histogram for properties like image quality (IQ), (CI), etc.
To call this module from script add "'doPropss', 1" to tasklist.

### viewPhases
Plot phases map and polefigures for each phases.

### viewGrains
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

### viewOR
Find optimal orientation relationship from stell sample after polymorphic transformation

### viewSizes
Determine size of grains

### viewParent
Determine prior austenite grains map