For processing a lot of sample you may write script file. It may be useful to see the example of script 'scripts/Example_analyzeData.m'.

Terms:
* **Sample** is the EBSD data from one scan from one physical sample. It is saved in one file on disk.
* **Region** is the part of sample. Region is usefull for big or inhomogeneous sample. Region is determine by coordinates. Scripts work this region.
* **Job** is the one calculation routine. Job may contain subjobs as parameters. Subjobs may have parameters to. Paramaters determine current calculation settings.
* **Chain** is the sequence of job. Simple chain used to simplify recalculation (you may restart only part or code). Complex chain use result of one jobs used as arguments for other. Part of the chain separate by '%%' to use MATLAB code section mechanism.
 

In script file you must:

1. Describe set of regions: sample id, region id and coordinates, skipping
2. Describe jobs and set its parameters
3. Organise chain (setup output)

More information about jobs you may gind in 'Jobs list' section).

Command `viewSamples()` start calculation with defined parameters. It has output parameters which can be used in next calculation.

MATLAB remark: in MATLAB you work with matrix (vector) and cell array. Cell array printed in curve brakes '{ }'.


###Region description

The size of next 4 cell arrays must be (Nx1), which N is the number of processing regions. It describe region which will be processing.

Cell array of sample ids - a name of sample. It cann't start from digital. 

Array of region ids - a name of region. For two region of one sample you must duplicate sample id in sample id array.

Array of region coordinaties - there are three possible format of coordinate definition: '0' - use full sample, [ x, y, w, h] - coordiantes of left corner (x,y) and width, height (w,h), [x1 y1; x2 y2; x3 y3] - coordinates of polygon.

Array of skipping - when you restart script it may be useful to skip some samples. Skipping option determine which samples must be skipped (1 - skip, 0 - process).

Example:

    samples = { 'x100_5', 'x100_5', 'x100_10'};
    regions = {  'reg01',  'reg02',    'full'};

    regxy   = {       0, [50,0, 50,50], [ 0 0; 0 10; 10, 0; 0 0]};
    skip    = {       0,         1,         0};


###Jobs description

Full list of jobs and jobs parameters you can find in section 'Jobs list'. Some options for calculation can by setting though 'varargin'

In script you must create 'tasklist'.

Example:

    MapVars = {'doOriMap', 1, 'doPoleMap', 1};
    tasklist = { 'doMaps', MapVars, 'doProps', 0};


###Organise calculation

After all preparation calculation started. You may create some chain of calculation (see example).
Output of 'viewSamples' sort by region. Function 'combineParamsByRegions' allow cobmine parameter for different region.

Example:

    MapVars = {'doOriMap', 1, 'doPoleMap', 0};
    tasklist = { 'doMaps', MapVars, 'doProps', 0};
    viewSamples( samples, regions, regxy, skip, tasklist, varargin{:});

    tasklist = {'doOR', {'continue', [25.50 7.52 20.50]*degree, 'freeSearch'}};
    out = viewSamples( samples, regions, regxy, skip, tasklist, varargin{:});
    out1 = combineParamsByRegions(out);
    varargin1 = [varargin, out1];

    tasklist = {'doGrains', {'doBndKOG', 1, 'doHistNearKOG', 1}};
    viewSamples( samples, regions, regxy, skip, tasklist, varargin1{:});