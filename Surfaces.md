More details will follow!
Please look for now into GLPlot/examples
```Julia
N = 128
texdata = [zdata(i/N, j/N, 5) for i=1:N, j=1:N]
colordata = map(zcolor , texdata)
color = lift(x-> Vec4(sin(x), 0,1,1), Vec4, Timing.every(0.1)) # Example on how to use react to change the color over time
#obj = toopengl(texdata) # This is the base case, where the Matrix is simply mapped as a surface, with white color
obj = toopengl(texdata, primitive=SURFACE(), color=colordata) 
```