# CSS INTRO

## Check whether the four cube faces are actually distinct

`index.html` assigns `--i:0` through `--i:3` to four spans, but [style.css](style.css) gives every span the identical `rotateX(90deg) translateZ(150px)` transform. The custom property is never read. In DevTools, compare the computed transform of the first and fourth spans: identical matrices mean overlapping faces rather than four sides. A future geometry fix should use the index to vary the face rotations; changing animation speed alone cannot separate them.
