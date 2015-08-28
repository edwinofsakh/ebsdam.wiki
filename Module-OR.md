This module try to optimize orientation relation for sample. It used for martensitic and bainitic steel.

General parameters:
* 'meanMisorientation' - (option) use misorientation between mean grain orientation


### doEpsCurve
plot epsilon curve (fraction of boundaries close to IVM for different value of epsilon)

Parameters:
* 'OR' - (param) selected OR for calculation (see getOR, default value 'KS')


### doOptimization
optimize orientation relation (for optimization parameters see optimizeOR2)

Parameters
* 'start' or 'continue' - (param) started from new OR or continue for setting OR
* 'firstView' - (option) plot distribution of deviation from IVM

* 'removeFar' - (option) at first remove orientation far from IVM and limit number of orientation (8000)

* 'freeSearch' - (option) Optimaze OR using MATLAB builtin  function fminsearch.
    * 'reportFile' - (param) IVM selection threshold
    * 'epsilon' - (param) handler to report file

* 'stepSearch' - (option) Optimize OR using stepping method
    * 'reportFile'    - (param) handler to report file
    * 'maxIter'       - (param) number of iteration
    * 'stepIter'      - (param) step size for each iteration
    * 'epsIter'       - (param) epsilon (IVM selction threshold) for each iteration

* 'areaSearch' - (option) calculate average deviation from IVM for part of Euler space (to visualize results use 'showOptim' function) 
    * 'fileName'      - name of file for reault saving
    * 'saveAngles'    - save list of deviations from IVM for each point
    * 'fullSearch'    - view full space from 0 to pi/2
    * 'searchRange'   - search range in radian for all Euler angles (if 'fullSearch' isn't set)
    * 'searchSteps'   - search range in radian for all Euler angles (if 'fullSearch' isn't set)
    * 'epsilon'       - IVM selection threshold