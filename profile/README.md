# AL-Z

Transparent, offline-first educational tools and analytics for Sri Lankan G.C.E. Advanced Level students across all six streams (Physical Science, Biological Science, Commerce, Arts, Engineering Technology, and Biosystems Technology).

AL-Z is an independent open-source project and is **not** affiliated with the Department of Examinations (DoE) or the University Grants Commission (UGC). All Z-score calculations run locally on the user's device; no raw exam marks or index numbers are collected.

## Repositories

| Repository | Purpose | Stack | Status |
| --- | --- | --- | --- |
| [AL-Z-web](https://github.com/ALevel-Z/AL-Z-web) | Web/PWA client, public dataset pipeline, hosting config | TypeScript, React, Vite, Vitest | Active (MVP vertical slice) |
| [AL-Z-android](https://github.com/ALevel-Z/AL-Z-android) | Native Android client | Kotlin, Jetpack Compose | Planned |
| [AL-Z-windows](https://github.com/ALevel-Z/AL-Z-windows) | Native Windows desktop client | C#, .NET, WinUI 3 | Planned |
| [AL-Z-ios](https://github.com/ALevel-Z/AL-Z-ios) | Native iOS client | Swift, SwiftUI | Deferred (no macOS build environment) |

## Design principles

- **Shared cross-platform contract:** every client runs the same golden-vector Z-score tests within `1e-9` internal tolerance and displays results to 4 decimal places.
- **Data provenance first:** official verified statistics, research estimates, synthetic fixtures, and user-supplied parameters are always explicitly labelled; missing data is never silently converted to zero.
- **Privacy by default:** account-free, offline-capable, zero mark telemetry.
