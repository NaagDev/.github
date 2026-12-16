# NaagDev

NaagDev is a GitHub technical services initiative under **Project Zero to Wealth**. We document Android build failures, share reproducible fixes and show how to verify the resulting APK.

## Android build rescue

[Follow the troubleshooting guide](https://github.com/NaagDev/github-actions-build-rescue) · [Review the changes](https://github.com/NaagDev/github-actions-build-rescue/compare/70604be...a2906ea) · [See the device screenshots](https://github.com/NaagDev/github-actions-build-rescue/blob/main/evidence/actions.md#screenshot-review)

The [first workflow](https://github.com/NaagDev/github-actions-build-rescue/actions/runs/49893252592) stopped before Gradle started. The shell could not find `sdkmanager`. We fixed SDK detection and used the tool’s explicit path when packages were missing.

The [second workflow](https://github.com/NaagDev/github-actions-build-rescue/actions/runs/49893393513) reproduced a separate AAPT2 dependency error. Restoring Google Maven to the project repositories let all 33 build tasks complete. The downloaded debug APK matched the runner’s SHA-256 and passed APK Signature Scheme v2 verification.

The tester installed the extracted APK on one Android phone and opened the app successfully. The [acceptance report](https://github.com/NaagDev/github-actions-build-rescue/blob/main/ACCEPTANCE.md) covers installation and first launch. Extended runtime stability, production signing and Google Play deployment were outside the test scope.

This independent technical demonstration contains no client code and represents no previous paid client work.

## Troubleshoot your own build

| First error | What to check |
| --- | --- |
| `sdkmanager: command not found` | Check the SDK location, command-line tools and executable search path. |
| Task not found | Run `./gradlew tasks --all` and check the module and variant. |
| Plugin not found | Check the plugin version and `pluginManagement.repositories`. |
| AAPT2 cannot resolve because no repositories are defined | Check for `google()` in `dependencyResolutionManagement.repositories`. |

Compare `./gradlew --version` locally and on the runner. Rebuild the same variant, then verify the APK against the log from that build. Adjust the path for your project.

```bash
./gradlew clean assembleDebug --stacktrace
apk=build/outputs/apk/debug/build-rescue-debug.apk
"$ANDROID_HOME/build-tools/35.0.0/apksigner" verify --verbose --print-certs "$apk"
sha256sum "$apk"
```

[GitHub Actions logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/using-workflow-run-logs) · [Gradle repositories](https://docs.gradle.org/current/userguide/centralizing_repositories.html) · [Android APK verification](https://developer.android.com/tools/apksigner)

## GitHub experience

N-Educate provides examples of our founder’s experience with GitHub Actions, automated Android builds, release artifacts and repository documentation.

## Paid technical assistance

| Service | Introductory price in USD |
| --- | ---: |
| Build diagnosis and written repair plan | $15 |
| Repair of one GitHub Actions workflow | From $30 |
| Android build and deployment assistance | From $50 |

We agree on scope, price and timing before work begins. We use AI-assisted development with client approval.

Contact **quotepilotsolutions@gmail.com** with the expected outcome and a redacted error excerpt. Keep credentials, signing keys and private source code out of public issues.
