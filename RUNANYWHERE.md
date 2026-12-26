# RunAnywhere mlx-audio-swift fork

This fork is upstream `Neywa-Labs/mlx-audio-swift` at a stable release with one
change: `Package.swift` takes MLX from `RunanywhereAI/mlx-swift`, which adds
faster 1-bit kernels for the PrismML Bonsai models. SwiftPM allows only one URL
per package, so the RunAnywhere SDK, our `mlx-swift-lm` and this package must all
name the same `mlx-swift`.

No audio code is changed here. Audio fixes belong upstream.

## Tags

Existing tags are never moved, and this repository is never deleted: published
SDK releases pin it. New tags take the upstream minor version and a patch number
from 100 up, so `0.2.100` is the first RunAnywhere tag on upstream 0.2.2.

## Moving to a newer upstream release

1. Branch `runanywhere-<version>` from the upstream tag.
2. Change the `mlx-swift` pin to our newest tag. Nothing else.
3. Transcribe and speak one sentence on a Mac, tag, then move the pin in
   `runanywhere-sdks` together with `mlx-swift` and `mlx-swift-lm`.
