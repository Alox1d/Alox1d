<p align="center">
  <a href="https://ab-apps.ru/">
    <picture>
      <source media="(max-width: 560px), (min-width: 768px) and (max-width: 900px)" srcset="assets/banner-en-compact.svg">
      <img src="assets/banner-en.svg" width="100%" alt="A/B Apps · Alexander Baranov. Android. Attention to detail. Visit my portfolio in Russian.">
    </picture>
  </a>
</p>

I’m **Alexander Baranov**, an Android engineer working on [installment payments](https://ab-apps.ru/case-wb.html) at **Wildberries**. Previously at [VK ID](https://ab-apps.ru/case-vk.html), I helped fix cross-app sign-in when two apps expected different data formats.

On my own projects, I use **AI** to review code and spot edge cases worth testing.

Building something interesting on mobile, especially on **Android** or **Kotlin Multiplatform (KMP)**? I’d love to hear about it.

<p align="center">
  <a href="https://ab-apps.ru/"><b>Portfolio (RU) ↗</b></a>
  &nbsp; · &nbsp;
  <a href="https://t.me/Alox1d"><b>Telegram ↗</b></a>
</p>

## [DateParser Kotlin ↗](https://github.com/Alox1d/dateparser-kotlin)

I maintain a Kotlin Multiplatform library that parses English and Russian dates, times, ranges and recurring schedules. It runs offline on Android, JVM and iOS.

> `Buy milk tomorrow at 7pm`<br>**Buy milk** · Tomorrow, 19:00

In the [Android demo (GIF)](assets/dateparser-reminder-demo.gif), you can edit both fields before saving. Buying the milk is still up to you.

<details>
<summary><strong>A/B · Is May a month or a person?</strong></summary>

Add one word and the date changes. So does the reminder title.

- **A** · `Call May 2nd 2027 at 5pm` → **Call** on May 2.
- **B** · `Call May 2nd March 2027 at 5pm` → **Call May** on March 2.

In B, `2nd March` already tells us the day and month. The parser leaves `May` in the title. [See the regression test ↗](https://github.com/Alox1d/dateparser-kotlin/blob/v1.2.0/dateparser/src/commonTest/kotlin/io/github/alox1d/dateparser/EnglishOrdinalDateTest.kt#L45-L56)

</details>

[Docs](https://alox1d.github.io/dateparser-kotlin/en/) · [Maven Central](https://central.sonatype.com/artifact/io.github.alox1d/dateparser-kotlin) · [Latest release](https://github.com/Alox1d/dateparser-kotlin/releases/latest)

My [reminder walkthrough](https://alox1d.github.io/dateparser-kotlin/en/kmp-reminder-demo/) appeared in **Kotlin Weekly, issue 535**. [How I test all three platforms ↗](docs/dateparser-cross-platform.md)

## Upstream fixes

- **[kotlin-csv](docs/kotlin-csv-surrogate-boundary.md)** · 8,191 ASCII letters and one emoji were enough to corrupt a CSV field. I fixed the writer so a buffer flush can’t split a surrogate pair.
- **[Koin](https://github.com/InsertKoinIO/koin/pull/2476#issuecomment-7905685214)** · Replacing a parameter with `null` could cause a crash. The maintainers cherry-picked my fix into [4.3.0-Beta1](https://github.com/InsertKoinIO/koin/releases/tag/4.3.0-Beta1).
- **[ktoml](https://github.com/orchestr7/ktoml/pull/399)** · I fixed integer validation so the parser rejects `1__0` and `0x_FF`. All 19 related conformance tests now pass.

[More contributions and their review status ↗](docs/upstream-contributions.md)

## My Android apps

### <a href="https://ab-apps.ru/case-chatevent.html"><img src="assets/chatevent-icon.svg" width="28" height="28" align="center" alt="">  Chatevent ↗</a>

I’m building a commercial planner with Jetpack Compose, Room and Glance. Write a task in a chat, open it from a calendar widget and mark it done from a notification. [Screenshot](assets/chatevent-framed.webp)

### <a href="https://github.com/Alox1d/wordnote"><img src="assets/wordnote-icon.png" width="28" height="28" align="center" alt="">  WordNote ↗</a>

WordNote uses Huawei ML Kit to turn speech and text in photos into editable notes. For reminders, I ported [Alexey Orazov’s date-parser](https://github.com/alordash/date-parser) to Kotlin. I won the [Huawei Cup 2020 APP student category](https://www.huawei.ru/news/obyavleny-luchshie-razrabotchiki-mobilnykh-prilozheniy-v-ramkakh-sorevnovaniya-huawei-cup-2020/) with this graduation project. [Watch the demo](https://www.youtube.com/watch?v=rDJz7HMdjpE)

## Writing and speaking

- [How we built SmartFlow for VK ID](https://habr.com/ru/companies/vk/articles/780194/) · [Habr](https://habr.com/ru/users/alox1d/), 2024 (RU)
- [Android accessibility in VK ID](https://www.youtube.com/watch?v=I-RDPgL3i8g) · VK Inclusion 2023, published by VK Team in 2024 (RU)

<details>
<summary>More tools, Android samples and coursework</summary>

### Tools and earlier projects

- [CSPSigner](https://github.com/Alox1d/act-signer) signs batches of files with CryptoPro CSP on Windows and verifies the detached signatures. [English guide](https://github.com/Alox1d/act-signer/blob/main/README.en.md)
- [PCBCalc](https://github.com/Alox1d/PCBCalc) calculates PCB vibration and reliability and exports a Word report. My 2018 graduation project at Ivanovo Energy College.
- [WordNote screenshot](assets/wordnote-framed.webp) · [App walkthrough (RU)](https://ab-apps.ru/case-wordnote.html) · [DateParser integration draft](https://github.com/Alox1d/wordnote/pull/3)

### Android samples

- [vkvoicenotes](https://github.com/Alox1d/vkvoicenotes) records and plays voice notes with Android Views, Room and ExoPlayer.
- [CustomViewTest](https://github.com/Alox1d/CustomViewTest) explores Canvas drawing, bitmap shaders and saved state.
- [AndroidCore](https://github.com/Alox1d/AndroidCore) collects my Java and Kotlin experiments with concurrency, coroutines and Flow.

### Course exercises

I followed and adapted these projects while learning Android. The repositories preserve the original contributors’ work.

- [VKNewsApp](https://github.com/Alox1d/VKNewsApp) explores a paginated news feed with Jetpack Compose and Flow.
- [ComposeAnimations](https://github.com/Alox1d/ComposeAnimations) covers transitions, shapes and colors. Original contributor credits include [sumin93](https://github.com/sumin93).
- [MVI-Weather-App](https://github.com/Alox1d/MVI-Weather-App) is an unfinished exercise with MVIKotlin, Decompose and Room.

</details>
