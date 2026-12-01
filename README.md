# Screen2Sleep (SIC AI 18 Capstone, Group 3)

An Android app that helps university students keep to their own bedtime. While the person is in an app late in the evening, it predicts how much longer that session is likely to last and, if it will probably run past their target bedtime, sends one calm reminder with a range and the sleep this may cost. The person always decides; nothing is blocked.

- **Model A:** remaining minutes of the current app session (Weibull AFT with a per-user offset, trained on LSApp)
- **Model B:** minutes of sleep a later bedtime costs this person (random-slope mixed model by wake-time regularity, GLOBEM)
- **Deployment:** on-device. Both models run inside the app; no server, no network permission, all data stays on the phone.

## Repository

| Path | Content |
|---|---|
| [`tasks/`](tasks) | Submissions for each capstone task (reports, presentation) |
| [`code/`](code) | Full source: Python model training and export, Android app ([code/README.md](code/README.md)) |
| [`DEPLOYMENT.md`](DEPLOYMENT.md) | How the app is built, signed, released and installed |
| [`.github/workflows/android.yml`](.github/workflows/android.yml) | CI: tests both halves, builds the APK, publishes releases |

## Try it

Download `screen2sleep-v0.1.0.apk` from the [v0.1.0 release](https://github.com/yusufcanzdemir/screen2sleep/releases/tag/v0.1.0) and install it on an Android 9+ phone (see [DEPLOYMENT.md](DEPLOYMENT.md#4-install-on-a-phone)).

The full development history (branches, commits, CI runs) is in the team repository: [github.com/yusufcanzdemir/screen2sleep](https://github.com/yusufcanzdemir/screen2sleep). `code/` is a snapshot of its `main` branch.
