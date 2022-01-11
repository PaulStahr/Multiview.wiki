# Coordinate Systems:
## Equidistant

![f1]


[f1]: http://chart.apis.google.com/chart?cht=tx&chl=\begin{pmatrix}r_{se}\\\rho_{se}\end{pmatrix}=\begin{pmatrix}\sqrt{x_{se}^2,y_{se}^2}\\\atan2(y_{se},x_{se})\end{pmatrix}

[comment]: <> (*E = mc<sup>2</sup>*)

## Flow
Flow is measured in Radians per frame. The magnitude of the flow is independent of the position on the projection and scales linearly with the motion per frame. A test-script with a python reference implementation can be found in [test-flow](https://github.com/PaulStahr/Multiview/tree/master/test/flow).