### Approximated
Apply non-eucledean geometry already in the vertex stage, bypassing the computational intensive creation of cubemaps. This can be faster by a factor up to 5, but distort large faces.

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