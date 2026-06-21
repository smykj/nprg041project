Rough concept:
  First, the main function parses the config xml, and creates all the necessary 
  objects - all the BRDF's (materials), solids (spheres, planes), lights. It 
  also creates the 'scene hierarchy' object, which holds all this data.
  
  The camera object is also created, which has the 'Raycast()' function. This
  function gets a reference to the scene hierarchy and starts the rendering.

  The rendering works by first creating all the 'ray' objects, then they are 
  passed one by one to the scene hierarchy which calculates what the ray hits,
  and what color it is.

  The camera then saves the results in a bitmap and returns it, the main function
  then saves it into a .png file.

camera.hpp
  Besides the camera struct, this file contains 'PixelUnit' and 'ComputeUnit'.
  Pixel unit is used to create all the rays for a given pixel, and later to
  trigger the computation using the scene hierarchy. Compute unit holds a 16x16 
  grid of pixel units, and its purpose is so that the granularity of work when 
  multithreading is reasonable and doesnt introduce too much overhead. Compute
  unit is also the one that ends up saving the result into the bitmap.

  Inside the 'Raycast()' function of the camera, it creates all the compute units,
  and puts them in a queue. Then, it creates a thread pool where every thread keeps
  taking compute units from the queue and comutes them until the queue is empty.

scene_hierarchy.hpp/cpp
  The scene_hierarchy file also has definitions for the InnerNode and LeafNode.
  The solids in the scene_hierarchy are organized in a tree structure, where the
  inner nodes contain a translation-scale-rotation matrix, and the leaf nodes
  contain solids in a "default" position and rotation. The scene hierarchy computes
  the ray scene intersection by translating the ray as it traverses the structure,
  so that when it gets to a leaf node, the computation is much simpler, because
  in the local space, the solid is always in a very simple position.
  
  Since this is a raytracer, computation of a ray hit is recursive, down to 
  max_recursion. The recursion stops by itself if the ray doesnt hit anything,
  and its given the background color as a result.

solids.hpp/cpp
  These files contain the definitions of the solids and the brdf's. Because of 
  that, most of the content are the equations for computing the intersection of
  a ray with the given solid, and to compute the given brdf. How the equations 
  work is complicated and can be found in academic sources.  

  There is also the definition of the 'Light' struct which only holds data,
  and the 'colot_t' for manipulating color.

geometry.hpp/cpp
  These files contain all the primitive types for the geometry computations, as 
  well as a few more complicated geometry functions, like the inversion of a 4x4 matrix.
  
  Most of the computations are done "closed-form", i.e. specific to the size
  of the vector or matrix, because it's faster (allegedly). This also means that
  the content isn't particularly readable, but that is to be expected.
