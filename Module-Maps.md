### doRgnMap
Mark region on full map

![Marked region](http://cs625717.vk.me/v625717444/449c5/pBg530UwfWk.jpg)

### doOriMap
Plot orientation maps for X, Y and Z direction. Coloring according to IPF.

Parameters:
*  **'vectors'** directions for IPF colormap (defualt value [xvector, yvector, zvector])
*  **'vnames'**  name for vectors (defualt value ['X','Y','Z'])

![Orientation map](http://cs625717.vk.me/v625717444/449da/K2luTKinOHI.jpg)

### doPoleMap
Plot pole figure and inverse pole figure

Parameters:
*  **'vectors'** directions for IPF (defualt value [xvector, yvector, zvector])
*  **'vnames'** name for vectors (defualt value ['X','Y','Z'])
*  **'indices'** indicies for pole figure (defualt value [Miller(1,0,0),Miller(1,1,0),Miller(1,1,1)])

![Original pole figure](http://cs625717.vk.me/v625717444/449e8/j6W69Tk70GM.jpg)
![Original inverse pole figure](http://cs625717.vk.me/v625717444/449d3/2vq0nykc5dE.jpg)

### doODF
Calculate ODF plot ipdf and ODF section phi2 = 45*degree. Note: for calculation of ODF sample symmetry changed to '222'.

Parameters:
*  **'calcKernel'** calculate kernel else use kernel('de la Vallee Poussin','HALFWIDTH',6*degree);
*  **'vectors'** directions for IPF (defualt value [xvector, yvector, zvector])
*  **'vnames'** name for vectors (defualt value ['X','Y','Z'])
*  **'indices'** indicies for pole figure (defualt value [Miller(1,0,0),Miller(1,1,0),Miller(1,1,1)])

![Pole figure](http://cs625717.vk.me/v625717444/449ef/_D-A3ggzCSk.jpg)
![Inverse pole figure](http://cs625717.vk.me/v625717444/449cc/l15ZhvwMUms.jpg)
![Orientation ddistribution function](http://cs625717.vk.me/v625717444/449e1/MRgBb5DLBNw.jpg)