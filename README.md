# CSS INTRO

## Inspect the keyframes before tuning motion

[style.css](style.css) has an unqualified declaration block at the start and an `@keyframes animate` block whose `0%` selector lacks its declaration block. The `transform` declaration sits outside the intended frame, and `100%` is empty. In DevTools, inspect whether the named keyframes parse at all before changing the four-second duration. A malformed keyframe cannot produce the intended rotating stage; verify both endpoints after correcting the braces in a future code change.
