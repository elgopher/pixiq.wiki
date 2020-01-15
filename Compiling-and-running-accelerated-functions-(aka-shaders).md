# What is an Accelerated Function?

Accelerated Function is a special kind of function executed outside the CPU. 

The most obvious alternative to a CPU is the GPU installed on a video card. The architecture of such unit is dramatically different than CPU and it was specifically designed for image processing (mainly for 3D, but it can also be used in 2D). Video card might be used for efficient processing of large number of pixels - millions of operations each frame is not a problem.

But using a GPU is not an answer for every performance issue. GPU is efficient when the number of calls to the GPU driver is relatively small and the program is using batch processing extensively. The game should know in advance what it will draw next frame and it should reorder things accordingly to avoid switching shaders and binding textures. This may seriously complicate how the game or the engine is implemented.

Also there are number of cases where GPU is actually slower than CPU. The cost of executing driver call (such as OpenGL function) may be an order of magnitude higher than directly updating pixels in RAM. This is especially true for small images and textures. And in Pixel Art most (if not all) images are low-res.

But definitely the highest disadvantage of using Accelerated Functions is that you can't use Go programming language to write them. They are also extremely hard to debug and the source code become a mess real quickly.

We want to have an ability to run Accelerated Function for:
* manipulating large images (such as FullHD)
* running the post-processing on the whole screen
* and for all these cases when the CPU can't handle the load anymore

# Compiling 

