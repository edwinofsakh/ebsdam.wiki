For processing a lot of sample you may write script file. Example of script file 'scripts/Example_analyzeData.m'.

In script file you must:

1. Describe set of samples: sample id, region id and coordinates, skipping
2. Describe jobs and set its parameters
3. Organise jobs chain, setup output

Sample is the EBSD data file. Region is the part of sample. Region is usefull for big or inhomogeneous sample. Region is determine by coordinates.

When you rerun script it may be useful to skip some samples. Skipping option determine which samples must be skipped.

Job is part of calculation. For some jobs parameters may be set (see pages in Calculation options section).

Command 'viewSamples' start calculation with defined parameters.

