# When one emoji crosses a CSV buffer boundary

[kotlin-csv #189](https://github.com/jsoizo/kotlin-csv/pull/189) merged on November 8, 2026. The fix shipped in [2.1.0](https://github.com/jsoizo/kotlin-csv/releases/tag/2.1.0).

## Why 8,191 letters?

The writer buffered 8,192 UTF-16 code units before encoding a chunk as UTF-8. Each `a` takes one slot. The next character, 😀, takes two. With 8,191 letters already in the buffer, only the first half of the emoji fits.

```kotlin
val field = "a".repeat(8191) + "\uD83D\uDE00" + "tail"
val sink = Buffer()
CsvWriter().write(listOf(listOf(field)), sink)
sink.readString() shouldBe "$field\r\n"
```

With the old implementation, the writer encoded each half separately and corrupted the field. The [patch](https://github.com/jsoizo/kotlin-csv/pull/189/files) holds back a trailing high surrogate, flushes the rest of the buffer, then writes that surrogate at the start of the next chunk. The buffer stays bounded.

## The second test starts one character earlier

For `writeNullable`, the first field is null. The comma before the next field already takes one slot, so the input needs only 8,190 letters to hit the same boundary. Both tests compare the decoded output of a real `kotlinx.io.Buffer` with the expected row, including its line ending.

Both tests failed before the patch. My local `./gradlew jvmTest` run after the change passed all 258 tests. That run covered the JVM target only.

## What happens at the end of a stream?

In [#211](https://github.com/jsoizo/kotlin-csv/pull/211), the last character of a CSV could change the way a reader decoded text written **after** it. With ISO-2022-JP, ending a row in Japanese without a line terminator could leave the encoder in the wrong state for subsequent ASCII.

I wrapped the output stream so that closing the writer leaves the caller’s stream open. This lets the encoder finish while the caller can still write more bytes. The fix merged on December 17, 2026 and shipped in [2.1.1](https://github.com/jsoizo/kotlin-csv/releases/tag/2.1.1).

[Upstream contributions](upstream-contributions.md) · [Back to the profile](../README.md)
