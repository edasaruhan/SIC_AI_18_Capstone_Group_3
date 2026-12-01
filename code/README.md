# Screen2Sleep: source code

An Android app that helps university students keep to their own bedtime. In the evening it predicts how much longer the current app session is likely to last (Model A) and how much sleep running past bedtime may cost (Model B), and sends one calm reminder with that range. Both models run on the phone; there is no server. How the models get from Python to the phone is described in [../DEPLOYMENT.md](../DEPLOYMENT.md).

## Layout

| Folder | What it holds |
|---|---|
| `ml/model_a/` | Model A: LSApp session rules, landmark features, Weibull AFT with a per-user gamma-frailty offset |
| `ml/model_b/` | Model B: bedtime → sleep-cost mixed model by wake-time regularity (GLOBEM) |
| `ml/export/` | Writes the trained models to `params/*.json` and the parity cases to `parity/*.json` |
| `ml/tests/` | Python tests: session rules, features, personal offset, Model B recovery on synthetic nights |
| `ml/notebooks/` | Model A prototype notebook |
| `params/` | The deployed models (`model_a.json`, `model_b.json`) |
| `parity/` | Synthetic input/output cases the Kotlin runtime must reproduce |
| `shared/` | `app_categories.json`: package → app category table used by both Python and the app |
| `android/core/` | Plain Kotlin: model runtimes, session builder, usage sync, nights; runs in JVM unit tests |
| `android/app/` | The Android app (Jetpack Compose, Room, WorkManager, Health Connect) |

## Python (model side)

Python 3.11, run from this folder:

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
source .venv/bin/activate         # macOS / Linux
pip install -r ml/requirements.txt

python -m pytest ml/tests          # session rules + parity checks (no dataset needed)
python -m ml.model_a.sessions      # rebuild LSApp app sessions, print counts
python -m ml.model_a.train         # baselines vs Weibull AFT vs XGBoost AFT
python -m ml.export.model_a        # write params/model_a.json and parity/model_a_cases.json
```

## Data

No dataset is included in this repository.

- **LSApp (Model A):** download `lsapp.tsv.gz` from [github.com/aliannejadi/LSApp](https://github.com/aliannejadi/LSApp) and put it in `data/lsapp/`.
- **GLOBEM (Model B):** credentialed data; it stays on one team member's computer under its data use agreement. Only group-level aggregates were exported (`params/model_b.json`).

The tests and the app need neither dataset: they use the exported `params/` and the synthetic `parity/` cases.

## Android (app side)

- Android Studio (latest stable), JDK 17 or newer
- minSdk 28 (Android 9), target/compile SDK 37
- Open the `android/` folder in Android Studio (not this folder).

```bash
cd android
./gradlew test                 # :core parity + rule tests, :app unit tests
./gradlew :app:assembleDebug   # debug APK
./gradlew :app:assembleRelease # release APK (signed when android/keystore.properties exists)
```

Every build copies `params/*.json` and `shared/app_categories.json` into the APK, so the app always ships exactly the files Python exported.
