There are a lot of features hidden at the moment, as they just make sense with some more interactivity.
But you can choose between two algorithms, namely iso surfaces and maximum intensity projection.
You can also choose a color and the stepsiz (stepsize, with which the ray marches through the volume)

```Julia
obj = toopengl(volume, algorithm=algorithm, isovalue=isovalue, stepsize=stepsize, color=Vec3(1,0,0))
# algorithm == 1 -> maximum intensity projection
# algorithm == 2 -> iso surfaces
``` 