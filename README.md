# CSS INTRO

## Observe camera projection separately from face construction

[style.css](style.css) specifies `transform-style: preserve-3d` but no `perspective` declaration or `perspective()` transform. After resolving the malformed keyframes and face geometry, compare the corrected scene with and without an explicit perspective on an enclosing stage. Preserving a 3D hierarchy alone does not create perspective foreshortening; this helps distinguish depth projection from overlapping face transforms.
