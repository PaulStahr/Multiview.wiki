# Coordinate Systems:
## Equidistant

![f1]
![f2]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}r_{se}\\\\\rho_{se}\end{pmatrix}=\begin{pmatrix}\sqrt{x_{se}^2,y_{se}^2}\\\atan2(y_{se},x_{se})\end{pmatrix}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}x_{se}\\\y_{se}\end{pmatrix}=r_{se}\cdot\begin{pmatrix}\sin(\rho_{se})\\\\\cos(\rho_{se})\end{pmatrix}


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
### Pixel distance
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=R(x_{se},y_{se})=\begin{pmatrix}x_{se}\\\y_{se}\end{pmatrix}\cdot\begin{pmatrix}x_{se}\\\y_{se}\end{pmatrix}^T\cdot\frac{1}{x_{se}^2%2By_{se}^2}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=A(x_{se},y_{se})=\begin{pmatrix}y_{se}\\\\-x_{se}\end{pmatrix}\cdot\begin{pmatrix}y_{se}\\\\-x_{se}\end{pmatrix}^T\cdot\frac{1}{x_{se}^2%2By_{se}^2}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=R(x_{se},y_{se})%2BA(x_{se},y_{se})=ID
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=R(x_{se},y_{se})%2B\frac{\sqrt{x_{se},y_{se}}}{\sin\left(\sqrt{x_{se},y_{se}}\right)}\cdot%20A(x_{se},y_{se})

To get a transition of optic flow to motion blur we have to do the following calculation:<br />
Extract the radial and angular part<br />
![f3]<br />![f4]<br />
You can check that<br />
![f5]<br />
To get the number of pixels each point moves we can then multiply the flow with the following matrix<br />
![f6]<br />