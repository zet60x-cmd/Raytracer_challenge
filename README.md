# Raytracer

![Low-poly cat with mirror reflection and cast shadow](cat.png)

A ray tracer written from scratch in C++ and CUDA, built to learn how
rendering works. It follows the structure of *The Ray Tracer Challenge*
by Jamis Buck, with the rendering done on the GPU.

## Features
- Spheres, planes, boxes and triangles, placed with 4x4 transformation matrices
- Triangle meshes loaded from OBJ files (the image above is a low-poly cat)
- Shadows, mirror reflections and refractions.
- One GPU thread per pixel; the image is written as a PPM file
- Own vector, matrix and camera code (no math libraries; CUDA is the only dependency)

## Known issues and next steps
This is my first large project and the code is rough in places.
- **No acceleration structure.** I started on a BVH (a tree of bounding boxes
  that lets rays skip most triangles), but the book's recursive, pointer-based
  design does not map well to GPUs. The next step is a flat-array tree built
  on the CPU and traversed with a loop on the GPU.
- The mesh path is hard-coded in `main.cu`.
