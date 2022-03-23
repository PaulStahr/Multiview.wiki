## Coordinate System
Increasing the field of view close to 180° make it impossible to get a perspective projection. For this reason different non-eucledean geometries can be selected. The approximated versions calculate the transformation already in the vertex stage, bypassing the computational intensive creation of cubemaps, and thus beeing much faster but also add some distortion depending on the size of the projected triangles.

|Mode|Cubemap|Approximated|Link|
|--|--|--|--|
|Spherical|:heavy_check_mark:|:heavy_check_mark:|[wiki](https://en.wikipedia.org/wiki/Azimuthal_equidistant_projection)|
|Equirectangular|:heavy_check_mark:||[wiki](https://en.wikipedia.org/wiki/Equirectangular_projection)|
|Perspective|||[wiki](https://en.wikipedia.org/wiki/3D_projection#Perspective_projection)|
### Spherical
Multipass, Singlepass, Approximated
### Equirectangular
Multipass

## General
### Fov
Field of view in Degrees.

### Smoothing
Smoothing to apply over k frames into the past and future

## Flow
### Fallback
Use the next possible frame if the Past/Future frame was not tracked. Search direction is always to the center.
### Normalize
Divide by the number of frames which are between Past and Future. In the case of activated Fallback-operation this value will be adjusted.

## Performance
### Preresolution
The resolution of the intermediate cubemap. Each texture will have a size of k x k. The best choice of this value depends on the output-resolution and Field of view. If direct mapping is activated this should exactly match the output-resolution.
### Depthbuffer
Resolution of distance-values. Increase if you observe Z-fighting, ie. objects of slightly different distances don't hide each other correctly.
### Culling
Render only faces with specific normal-direction to increase performance.