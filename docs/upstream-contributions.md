# Upstream contributions

A selection of my contributions to other projects. Pull requests and release tags checked on **December 31, 2026**. All dates use UTC.

## Fixes in published versions

- [PLANR #15](https://github.com/PATILYASHH/PLANR/pull/15) · Smart Input now reads “the first Monday of next month” as a single date. I tested both timed and all-day reminders across a year boundary. Merged December 23. [0.8.1](https://github.com/PATILYASHH/PLANR/releases/tag/v0.8.1)
- [kotlin-csv #211](https://github.com/jsoizo/kotlin-csv/pull/211) · I fixed the JVM writer so the encoder finishes its work even when the caller keeps the output stream open. Merged December 17. [2.1.1](https://github.com/jsoizo/kotlin-csv/releases/tag/2.1.1) · [How this differs from #189](kotlin-csv-surrogate-boundary.md#what-happens-at-the-end-of-a-stream)
- [ktoml #399](https://github.com/orchestr7/ktoml/pull/399) · I added shared validation for signed and unsigned integers. The parser now rejects malformed literals such as `1__0` and `0x_FF`, passing 19 more TOML conformance cases. Merged November 10. [0.8.0](https://github.com/orchestr7/ktoml/releases/tag/v0.8.0)
- [Hoplite #609](https://github.com/sksamuel/hoplite/pull/609) · I fixed strict configuration loading so it recognizes HikariCP settings that the loader has already consumed. Merged November 9. [3.0.7](https://github.com/sksamuel/hoplite/releases/tag/v3.0.7)
- [kotlin-csv #189](https://github.com/jsoizo/kotlin-csv/pull/189) · A UTF-8 writer could corrupt an emoji if the two parts fell on opposite sides of a buffer flush. I kept the pair together and added two regression tests. Merged November 8. [2.1.0](https://github.com/jsoizo/kotlin-csv/releases/tag/2.1.0) · [Reproducer and fix](kotlin-csv-surrogate-boundary.md)
- [fast-compose #2](https://github.com/fast-compose/fast-compose/pull/2) · I fixed how the interpreter binds mixed positional and named arguments and added 19 regression tests. Merged November 3. [0.2.0](https://github.com/fast-compose/fast-compose/releases/tag/v0.2.0)

### Koin accepted the patch separately

[Koin #2476](https://github.com/InsertKoinIO/koin/pull/2476) fixed a crash when replacing an existing parameter with `null`. The maintainer [cherry-picked my commit](https://github.com/InsertKoinIO/koin/commit/607e721173de76349c736fe24ba78b141a97e6ed) and [confirmed its inclusion](https://github.com/InsertKoinIO/koin/pull/2476#issuecomment-7905685214) in [4.3.0-Beta1](https://github.com/InsertKoinIO/koin/releases/tag/4.3.0-Beta1). The PR itself closed without a merge on December 21.

## Other merged code

- [cron-descriptor #118](https://github.com/Salamek/cron-descriptor/pull/118) · I preserved Monday as the start of a weekday step such as `1/2` under zero-based numbering. Merged November 16.
- [nemo-editor #38](https://github.com/Ma7moud3ly/nemo-editor/pull/38) · I fixed the formatter so it preserves Kotlin identifiers that start with keywords. Merged November 3.
- [biweekly #136](https://github.com/mangstadt/biweekly/pull/136) · I kept the 24-hour clock in lookups of time zone observance boundaries. Merged November 3.

## Merged documentation and catalogue entries

- [kotlin-csv #212](https://github.com/jsoizo/kotlin-csv/pull/212) · Documented why a final empty record can disappear when the writer omits the last line terminator. Merged December 17.
- [kotlin-csv #210](https://github.com/jsoizo/kotlin-csv/pull/210) · Corrected the example for reading a file without stripping the byte order mark. Merged December 8.
- [awesome-kotlin #1204](https://github.com/Heapy/awesome-kotlin/pull/1204) · Added DateParser Kotlin to the library catalogue. Merged October 30.

## Open pull requests

- [Kotlin script examples #38](https://github.com/Kotlin/kotlin-script-examples/pull/38) · Process standard input line by line in a `.main.kts` script.
- [Kotlin Telegram Bot #373](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/373) · Deserialize invite-link responses correctly.
- [Kotlin Telegram Bot #374](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/374) · Handle game callbacks that have no callback data. [Compatibility and dispatch tests](kotlin-telegram-bot-callbacks.md)
- [Kotlin Telegram Bot #375](https://github.com/kotlin-telegram-bot/kotlin-telegram-bot/pull/375) · Demonstrate how to review a reminder and confirm it before scheduling. The optional sample uses DateParser Kotlin.
- [ktlint-gradle #1129](https://github.com/JLLeitschuh/ktlint-gradle/pull/1129) · Invalidate stale lint results after deleting source files.
- [ksvg #19](https://github.com/nwillc/ksvg/pull/19) · Emit XML declarations only for standalone SVG documents.
- [awesome-kotlin #162](https://github.com/mcxiaoke/awesome-kotlin/pull/162) · Propose a DateParser Kotlin entry for a separate catalogue maintained by mcxiaoke.

## Draft

[Telegram Desktop #31523](https://github.com/telegramdesktop/tdesktop/pull/31523) covers [Markdown shortcuts inside article toggles](https://github.com/telegramdesktop/tdesktop/issues/31518). The draft still needs a full application build and UI verification. A separate [upstream fix](https://github.com/telegramdesktop/tdesktop/commit/1c3a3de52715f0a2842c086997f8275b12eb29e8) addressed the slash menu.

## Other PRs closed without a merge

- [BotCommands #278](https://github.com/freya022/BotCommands/pull/278) · Proposed a Discord timestamp example with a local date and time zone. The [maintainer](https://github.com/freya022/BotCommands/pull/278#issuecomment-8194568206) preferred Discord’s built-in date input and wanted to avoid another dependency. Closed December 29.
- [cronsim #8](https://github.com/cuu508/cronsim/pull/8) · Proposed a fix for reverse iteration from a fractional start time. Closed November 4.

[Back to the profile](../README.md)
