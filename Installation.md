Now you can just install GLPlot by executing Pkg.add("GLPlot") in the Julia-REPL.
Note, that only 0.3- works well at the moment.

You might run into problems while installing GLFW, as the binary-fetching/compiling doesn't always work correctly.
Worst case scenario is, that you need to install GLFW by yourself.(http://www.glfw.org/)

(On Unix you need cmake, xorg-dev and libglu1-mesa-dev, which can be install with e.g. `sudo apt-get install cmake xorg-dev libglu1-mesa-dev`)

Also, you need modestly modern video driver, which is not guaranteed on all platforms.
So, just try out your luck. 
If Pkg.test("GLPlot") works, everything should work fine. 
Please report any errors that you get! :)