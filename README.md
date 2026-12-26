# CSS INTRO

## Inspect 3D context across the nested face wrapper

In [style.css](style.css), `.cube` has `transform-style: preserve-3d` but the positioned `.cube div` wrapper around the spans does not. That property is not inherited. After fixing the separate face-positioning and animation syntax, inspect this intermediary wrapper; if the faces remain flattened in a later revision, preserve their 3D context explicitly on the wrapper rather than adding more rotation to the body.
