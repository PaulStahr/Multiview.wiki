# Coordinate Systems:
## Equidistant

![f1]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}r_{se}\\\rho_{se}\end{pmatrix}=\begin{pmatrix}\sqrt{x_{se}^2,y_{se}^2}\\\atan2(y_{se},x_{se})\end{pmatrix}



[d]: http://chart.apis.google.com/chart?cht=tx&chl=\sqrt{x^2%2By^2%2Bz^2}

[comment]: <> (*E = mc<sup>2</sup>*)
# Measures
|Mode|Description|Dimension|Formular|Precision|Reference Test|
|--|--|--|--|--|--|
|Rendered|Mapped object color|3|(r,g,b)|uint8||
|Index|Mapped index value|1|i|uint32||
|Depth|Euclidean distance|1|![d]|float|[test-depth](https://github.com/PaulStahr/Multiview/tree/master/test/depth)|
|Position|3d-Position|3|(x,y,z)|float|[test-position](https://github.com/PaulStahr/Multiview/tree/master/test/position)|
|Flow|Radians or relative distance change per frame|3|(x,y,d)|Half-float|[test-flow](https://github.com/PaulStahr/Multiview/tree/master/test/flow)|

## Flow
The magnitude of the flow is independent of the position on the projection and scales linearly with the motion per frame. The direction of the flow is independent of the speed of motion. The first two components encode the motion tangential to the the view, the last one orthogonal to it.