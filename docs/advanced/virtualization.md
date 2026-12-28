# Virtualization

VibeDND does not support sorting in a virtualized list, such as one of [VibeVirtual](https://github.com/vibejs/vibevirtual).

Dnd-kit collides against registered mounted elements. An offscreen unmounted row has no measured target. Stable IDs alone do not provide offscreen insertion positions. Removing the active source cancels its operation in VibeDND.

A future integration needs a persistent drag source or engine-supported source representation, mounted sentinel zones, deliberate overscan, scroll-to-index behavior, and a verified mapping from virtual positions to canonical indexes. Keep the virtualizer optional and use its public API. A test with a short list that is not virtualized proves nothing about it.
