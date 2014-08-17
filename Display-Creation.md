There are several ways of creating a window.
The simplest option is just to use:
`window = createdisplay()`
Options are:
```
using GLPlot, GLAbstraction
#=
		async: if true, renderloop gets started asyncronously, if not, you eed to start it yourself
			w: window width      
			h: window height
  eyeposition: position of the camera
  	   lookat: point the camera looks at
returns:
	window with window event signals
=#
createdisplay(;async=false, w=500, h=500, eyeposition=Vec3(1,1,0), lookat=Vec3(0))`
```
If you choose `async=false`, you need to start the (blocking) renderloop yourself. 

`renderloop(window)`

You can add plots to the display with `glplot()`.
Notice, that glplot is in some cases sensitive to order (for example with transparent objects).

The other way, to render the plots with full controle over camera, window and renderloop is done quite easily as well.
You just need to do the calls in createdisplay yourself, which enables you to for example change the inputs into the camera:
```Julia
using GLPlot, GLWindow, GLAbstraction
global window 	= createwindow("GLPlot", w, h) 
global pcamera 	= PerspectiveCamera(window.inputs, eyeposition, lookat)
global ocamera 	= OrthographicCamera(window.inputs)
@async renderloop(window)
```
The cameras needs to be global and with that exact name, as its needed for the default camera for creating the plotting objects. You can work around this, by supplying a camera as a parameter to glplot:
`glplot(somethingtoplot, camera=yourcamera)`

If you want to change the behaviour of the camera, you can just either pass over another dictionary of signals, than returned by window.inputs, or create the camera yourself.
For reference, here are the cunstructors for the cameras:
```Julia
#= 
Creates a perspective camera from a dict of signals

Args:

      inputs: Dict of signals, looking like this:
			[
				:window_size					=> Input(Vector2{Int}),
				:buttonspressed					=> Input(IntSet()),
				:mousebuttonspressed			=> Input(IntSet()), 
				:mouseposition					=> mouseposition, -> Panning + Rotation
				:scroll_y						=> Input(0) -> Zoomig
			]
  eyeposition: Position of the camera
	lookatvec: Point the camera looks at
=#
function PerspectiveCamera{T}(inputs::Dict{Symbol,Any}, eyeposition::Vector3{T}, lookatvec::Vector3{T})
#= 
Creates a perspective camera from signals, controlling the camera
Args:

   window_size: Size of the window
   		  zoom: Zoom
   eyeposition: Position of the camera
     lookatvec: Point the camera looks at
     	
     	xtheta: xrotation angle
     	ytheta: yrotation angle
     	ztheta: zrotation angle
     	
     	xtrans: x translation
     	ytrans: y translation
     	ztrans: z translation
		   fov: Field of View
	  nearclip: Near clip plane
	   farclip: Far clip plane

=#
function PerspectiveCamera{T <: Real}(
					window_size::Signal{Vector2{Int}},# = iVec2(50,50),
					
					eyeposition::Vector3{T},
					lookatvec::Vector3{T},
					xtheta::Signal{T},
					ytheta::Signal{T},
					ztheta::Signal{T},

					xtrans::Signal{T},
					ytrans::Signal{T},
					ztrans::Signal{T},

					fov::Signal{T},
					
					nearclip::Signal{T},
					farclip::Signal{T}
	)

#= 
Creates an orthographic camera from a dict of signals
Signals needed:
[
	:window_size					=> Input(Vector2{Int}),
	:buttonspressed					=> Input(IntSet()),
	:mousebuttonspressed			=> Input(IntSet()), 
	:mouseposition					=> mouseposition, -> Panning
	:scroll_y						=> Input(0) -> Zoomig
]
=#
function OrthographicCamera(inputs::Dict{Symbol, Signal})
#= 
Creates an orthographic camera from signals, controlling the camera
Args:

   window_size: Size of the window
   		  zoom: Zoom
  translatevec: Panning
normedposition: Pivot for translations

=#
function OrthographicCamera{T}(
									windows_size::Signal{Vector2{Int}},
									zoom::Signal{T},
									translatevec::Signal{Vector2{T}},
									normedposition::Signal{Vector2{T}}
								)
```
