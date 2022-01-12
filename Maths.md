# Coordinate Systems:
## Equidistant

![f1]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}r_{se}\\\rho_{se}\end{pmatrix}=\begin{pmatrix}\sqrt{x_{se}^2,y_{se}^2}\\\atan2(y_{se},x_{se})\end{pmatrix}

[comment]: <> (*E = mc<sup>2</sup>*)
# Measures
## Flow
|Entity|Information|
|--|--|
|Measure|Radians or relative distance change per frame|
|Dimensions|3|
|Precision|Half float|
|Reference Test:|[test-flow](https://github.com/PaulStahr/Multiview/tree/master/test/flow)|

The magnitude of the flow is independent of the position on the projection and scales linearly with the motion per frame. The direction of the flow is independent of the speed of motion. The first two components encode the motion tangential to the the view, the last one orthogonal to it.

## Depth
|Entity|Information|
|--|--|
|Measure|Euclidean distance|
|Dimensions|1|
|Precision|float|
|Reference Test:|[test-depth](https://github.com/PaulStahr/Multiview/tree/master/test/depth)|

## Position
|Entity|Information|
|--|--|
|Measure|3d-position|
|Dimension|3|
|Precision|float|
|Reference Test:|[test-position](https://github.com/PaulStahr/Multiview/tree/master/test/position)|