# CSS INTRO

## Separate cube rotation from face placement

In [style.css](style.css), the `animate` keyframes keep the X tilt and turn the cube around Y. A separate `rotateX(90deg) translateZ(150px)` places a face. Change the keyframes for the motion; change face transforms only when altering the geometry.
