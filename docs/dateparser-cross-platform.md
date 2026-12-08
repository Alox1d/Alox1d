# Building and verifying DateParser Kotlin across platforms

[Repository](https://github.com/Alox1d/dateparser-kotlin) · [Maven Central](https://central.sonatype.com/artifact/io.github.alox1d/dateparser-kotlin) · [Documentation](https://alox1d.github.io/dateparser-kotlin/en/)

## The problem

Natural-language date input is convenient for reminders, but a wrong interpretation can silently schedule something at the wrong time. Parsing is also different from scheduling: a match needs an explicit reference time and timezone, and an app must let the person review the result before saving.

I maintain DateParser Kotlin, a Kotlin Multiplatform adaptation of the [original date-parser](https://github.com/alordash/date-parser). The library handles English and Russian expressions offline on JVM, Android and iOS.

## Engineering decisions

- Keep parsing in shared Kotlin code; do not require Android Context or network access.
- Accept an explicit reference instant, timezone and date order. Conversions for named zones use the rules available to the runtime.
- Return structured matches, rather than silently creating reminders or claiming complete natural-language coverage.
- Treat invalid and ambiguous input conservatively. [PR #16](https://github.com/Alox1d/dateparser-kotlin/pull/16) tightened short slash-year parsing; [PR #17](https://github.com/Alox1d/dateparser-kotlin/pull/17) rejects malformed explicit clock expressions after date cues.
- Document the public 1.x API and use Kotlin ABI snapshots for JVM, Android and both iOS arm64 targets. A separate consumer covers how the parser distinguishes ambiguous dates from partial matches. [Compatibility contract](https://github.com/Alox1d/dateparser-kotlin/blob/v1.0.0/README.md#compatibility-in-1x)
- Separate the parser from UI and scheduler ownership. The [Android demo](https://alox1d.github.io/dateparser-kotlin/en/kmp-reminder-demo/) includes an editable confirmation step.

## Independent verification

The project's [CI workflow](https://github.com/Alox1d/dateparser-kotlin/actions/workflows/ci.yml) tests JVM and Android code, produces local Maven publications, checks consumers in separate builds and runs iOS simulator tests on macOS runners.

For [1.0.0](https://github.com/Alox1d/dateparser-kotlin/releases/tag/v1.0.0), I verified five published Maven modules and 28 PGP signatures. The shared Kotlin sources and the Android facade in the archives matched the release commit. The independent consumer ran 23 tests each on JVM and Android host and built both iOS arm64 variants using the public dependency. The SwiftUI demo also passed on the simulator against the published library. [Maven Central](https://central.sonatype.com/artifact/io.github.alox1d/dateparser-kotlin/1.0.0) · [Release workflow](https://github.com/Alox1d/dateparser-kotlin/actions/runs/48076099246) · [Consumer CI](https://github.com/Alox1d/dateparser-kotlin/actions/runs/48081077089)

The earlier [0.1.4 release](https://github.com/Alox1d/dateparser-kotlin/releases/tag/v0.1.4) included runtime checks on Java 8 and an Android 8 (API 26) emulator. Public ABI comparison against 1.0.0 matched on JVM, Android and both iOS targets.

The [proposed Telegram reminder sample](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/375) shows how a JVM bot can preview a parsed reminder and schedule the saved instant only after confirmation. The upstream PR is open.

In WordNote, I connected the published DateParser 1.0.0 Android artifact to the existing reminder editor in an opt-in Android 8+ build. In airplane mode on API 26, the title action filled the editable title, date and time from one line of text. Both build configurations passed their unit tests and lint. [WordNote integration draft](https://github.com/Alox1d/wordnote/pull/3)

## Limits and lessons

A parser can return a plausible date without understanding every instruction around it. Real applications should preserve the original text, display the resolved timezone and calendar time, and require confirmation for consequential actions. A successful parser test does not establish successful reminder delivery or alarm behavior on a physical device.

The cross-platform test matrix also matters operationally: checking independent consumers catches publishing/configuration errors that unit tests inside the library itself cannot find.
