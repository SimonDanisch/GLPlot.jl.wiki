With GLPLot you can view basically every OpenGL texture.
As GLTextures are not only used for images, but for all kinds of purposes, this is pretty helpful.
You can create a texture from a matrix, or from a path pointing to an image.
Most image formats are supported, thanks to the awesome package Images.jl.
By now, you have some extended functionality available, like applying filter kernels and stretching the values to a certain range.

API:
```Julia
#Using ImmutableArrays for colors (Vec4 --> Vector4{Float32):
a = Texture([Vec4(i/512,j/512,0,1)for i=1:512, j=1:512])
# Without ImmutableArrays, the color dimension is not known and you need to supply it
b = Texture([(i*j)/512^2 for i=1:512, j=1:512], 1) 

```