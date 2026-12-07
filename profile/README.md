# CommitDuo

```text
$ git log --oneline --format="%an" | sort -u
Joy
Liel
```

A two-person developer team. We design, build and ship software end to end: architecture, implementation, testing and release.

## Team

| Member | GitHub | Focus |
|---|---|---|
| Joy | [@joyncode](https://github.com/joyncode) | TBD |
| Liel | [@LielBacalso](https://github.com/LielBacalso) | TBD |

## Projects

| Repository | Description | Stack | Status |
|---|---|---|---|
| [SyncWave](https://github.com/CommitDuo/SyncWave) (private) | Android app for synchronized audio playback and shared listening | Kotlin, Media3 ExoPlayer, NewPipe Extractor | `in development` |
| [ShopWise](https://github.com/CommitDuo/ShopWise) (private) | Android app that compares Shopee and Pinduoduo prices in one search | Kotlin, Jetpack Compose, WebView, MediaPipe | `in development` |

## Workflow

```text
issue  →  feature/<name>  →  pull request  →  review  →  main  →  release
```

- **Issues** track every feature, bug and task.
- **Branches** isolate work. Nothing is committed directly to `main`.
- **Pull requests** require a review from the other member before merging.
- **Releases** are tagged with semantic versions (`vMAJOR.MINOR.PATCH`).

## Stack

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-34A853?style=flat-square&logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
