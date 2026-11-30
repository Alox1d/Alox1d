# Upstream contributions

This is a selected record of changes submitted to upstream projects, checked on **December 1, 2026**. Each pull request links to its current status and maintainer feedback.

## Merged

| Project | Contribution | Outcome |
| --- | --- | --- |
| [cron-descriptor #118](https://github.com/Salamek/cron-descriptor/pull/118) | Preserve the Monday start of weekday steps under zero-based numbering. | **Merged** November 17, 2026 (Moscow time) |
| [ktoml #399](https://github.com/orchestr7/ktoml/pull/399) | Reject malformed TOML integer literals and enable 19 conformance cases. | **Merged** November 10, 2026 |
| [Hoplite #609](https://github.com/sksamuel/hoplite/pull/609) | Mark consumed Hikari settings as used during strict configuration loading. | **Merged** November 9, 2026 |
| [kotlin-csv #189](https://github.com/jsoizo/kotlin-csv/pull/189) | Keep surrogate pairs intact across UTF-8 buffer flushes ([case study](kotlin-csv-surrogate-boundary.md)). | **Merged** November 8, 2026 |
| [awesome-kotlin #1204](https://github.com/Heapy/awesome-kotlin/pull/1204) | Added DateParser Kotlin to the Kotlin library catalogue. | **Merged** October 30, 2026 (catalogue entry, not a code change) |
| [fast-compose #2](https://github.com/fast-compose/fast-compose/pull/2) | Preserved mixed named and positional argument order in the Kotlin/Compose interpreter. | **Merged** November 3, 2026 (19 focused regressions) |
| [nemo-editor #38](https://github.com/Ma7moud3ly/nemo-editor/pull/38) | Preserved Kotlin identifiers that begin with keywords. | **Merged** November 3, 2026 |
| [biweekly #136](https://github.com/mangstadt/biweekly/pull/136) | Used a 24-hour clock for timezone observance boundaries. | **Merged** November 3, 2026 |

## Proposed changes

These PRs remain **open**. Their tests and review outcomes are documented in each linked PR; a mergeable branch or passing local tests does not imply upstream acceptance.

| Project | Proposed change | Status |
| --- | --- | --- |
| [Koin #2476](https://github.com/InsertKoinIO/koin/pull/2476) | Handle null assignment in `ParametersHolder.set`. | Open |
| [Kotlin Telegram Bot #373](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/373) | Deserialize invite-link responses correctly. | Open |
| [Kotlin Telegram Bot #374](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/374) | Support game callbacks without callback data ([case study](kotlin-telegram-bot-callbacks.md)). | Open |
| [Kotlin Telegram Bot #375](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/375) | Optional reminder sample using published DateParser Kotlin 0.1.3, without changing the core library dependencies. | Open |
| [ktlint-gradle #1129](https://github.com/JLLeitschuh/ktlint-gradle/pull/1129) | Invalidate stale lint results after source deletion. | Open |
| [ksvg #19](https://github.com/nwillc/ksvg/pull/19) | Emit the XML declaration only for standalone SVG documents. | Open |

## Closed without merge

[cronsim #8](https://github.com/cuu508/cronsim/pull/8) proposed fixing reverse iteration from fractional starting times. The PR was closed without merging.

## Draft

[Telegram Desktop #31523](https://github.com/telegramdesktop/tdesktop/pull/31523) remains **draft**. Upstream [fixed the slash menu](https://github.com/telegramdesktop/tdesktop/commit/1c3a3de52715f0a2842c086997f8275b12eb29e8). [Markdown shortcuts inside toggles](https://github.com/telegramdesktop/tdesktop/issues/31518) remain open. The draft still needs a full application build and UI verification.

## Verification notes

Some examples of reported local checks: [kotlin-csv #189](https://github.com/jsoizo/kotlin-csv/pull/189) passed 258 JVM tests; JS, Wasm and Native tests were not run locally. [cronsim #8](https://github.com/cuu508/cronsim/pull/8) passed 113 tests and strict mypy. [biweekly #136](https://github.com/mangstadt/biweekly/pull/136) passed 1,158 tests with one skip. The optional [Telegram reminder sample #375](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/375) reports 43 new tests and a full project build. These checks describe the linked revisions; merge status is recorded above, and the checks do not establish a production release.

For shipped library maintenance, see [DateParser Kotlin's CI and publishing case study](dateparser-cross-platform.md).
