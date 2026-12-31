# `dash_mpd` (`Blood-Libs/dash-mpd`)

Pure Blood (`v0.0.26`) ISO/IEC 23009-1 MPEG-DASH (`.mpd`) Adaptive Video Streaming Manifest codec
over raw UTF-8 `[u8]` byte slices — **zero capabilities (`caps: []`), `0 unsafe`, `0 extern service`,
zero external dependencies**, compatible with **Native LLVM**, **BIR VM**, and freestanding
**`wasm32-unknown-unknown`** (`0` host imports).

## Features

- **Purpose-Built SIMD Streaming XML Scanner (`xml.blood`):**
  - Zero external XML dependencies; scans directly over `[u8]` with `std.bytes.find_byte*` without constructing an intermediate DOM.
  - Handles UTF-8 BOM, XML declarations/PIs (`<? ... ?>`), comments (`<!-- ... -->`), `<!DOCTYPE ...>`, `<![CDATA[ ... ]]>`, single- and double-quoted attributes, namespace prefixes (`xmlns`, `cenc:default_KID`, `cenc:pssh`, `mspr:pro`, `dashif:laurl`, `dvb:priority`), named & numeric entities (`&amp;&lt;&gt;&quot;&apos;&#dec;&#xhex;`), `xs:double` (`INF`/`-INF`/`NaN`), and zero-alloc fixed-stack unknown-element skipping (`MAX_XML_DEPTH = 64`).
- **Zero-Allocation ISO-8601 Duration & DateTime (`duration.blood`):**
  - `parse_iso8601_duration`: exact `IsoDuration { secs: u64, nanos: u32 }` (`PT1H23M45.5S`, `P1Y2M3DT4H5M6.7S`, `P2W`, nanosecond truncation, overflow-checked `total_millis()` / `total_nanos()`, canonical `format_iso8601_duration`).
  - `parse_iso8601_datetime`: Gregorian calendar & leap-year validated `IsoDateTime` (`Z`, `±HH:MM`, `±HHMM`, `±HH`, or omitted UTC), exact `to_unix_seconds()` / `to_unix_millis()`, canonical `format_iso8601_datetime`.
- **Complete ISO/IEC 23009-1 Data Model (`model.blood`, `parser.blood`):**
  - `Mpd` (`static`/`dynamic`, `profiles`, all presentation/buffer/update/timeshift/delay/segment durations, `availabilityStartTime`/`availabilityEndTime`/`publishTime`, `BaseURL`s, `Location`s, `ProgramInformation`, `Period`s, `UTCTiming`, `ContentProtection`).
  - `Period` (`id`, `start`, `duration`, `bitstreamSwitching`, `BaseURL`, `SegmentBase`/`SegmentList`/`SegmentTemplate`, `AdaptationSet`s, `EventStream`s + `Event`s).
  - `AdaptationSet` (`id`, `mimeType`, `contentType`, `lang`, `codecs`, `par`, `frameRate`, `min/maxBandwidth`, `min/maxWidth`, `min/maxHeight`, `segmentAlignment`, `subsegmentAlignment`, `startWithSAP`, `ContentProtection`, `Role`, `Accessibility`, `AudioChannelConfiguration`, `EssentialProperty`/`SupplementalProperty`, `Representation`s; `is_video()`, `is_audio()`, `is_subtitle()`, `subtitle_format()`).
  - `Representation` (`id`, `bandwidth`, `width`, `height`, `frameRate`, `sar`, `codecs`, `mimeType`, `audioSamplingRate`, `startWithSAP`, `BaseURL`, `SegmentBase` + `Initialization`/`RepresentationIndex`, `SegmentList` + `SegmentURL`, `SegmentTemplate` + `SegmentTimeline`).
  - **`SegmentTimeline` Repeat Resolver:** `SegmentTimeline.resolve_segments` resolves explicit/implicit `@t`, positive `@r`, and negative `@r` (`-1` repeat until next `@t` or period end).
  - **ISO/IEC 23009-1 §5.3.9.4.4 URL Template Expander:** zero-allocation `expand_segment_template_into` (and owned `expand_segment_template`) supporting `$$`, `$RepresentationID$`, `$Number$`, `$Time$`, `$Bandwidth$`, `$SubNumber$`, and printf width/format tags (`%0Nd`, `%Nd`, `%0Nu`, `%0Nx`, `%0NX`).
- **Zero-Allocation Streaming Summary (`scan_mpd_summary`):**
  - Single-pass manifest inspector returning `MpdSummary` with **0 heap allocations** (proven via `@budget(max_heap_allocs: 0)`).
- **Canonical Writer (`writer.blood`):**
  - `MpdWriter`, `write_mpd`, and `write_mpd_string` emitting canonical ISO/IEC 23009-1 UTF-8 XML 100% readable by both `dash_mpd.parse_mpd` and Rust `dash-mpd-core 0.1.1` / `dash-mpd 0.21.0`.

## Quickstart

```blood
namespace example

fn inspect(xml: [u8]) -> u64 fails { dash_mpd.DashMpdError } {
    // 1. Full ISO/IEC 23009-1 parse
    let mpd: dash_mpd.Mpd = dash_mpd.parse_mpd(xml)?

    // 2. Zero-allocation streaming summary
    let summary: dash_mpd.MpdSummary = dash_mpd.scan_mpd_summary(xml)?

    // 3. Expand a SegmentTemplate media URL with zero heap allocations
    let out: [u8; 128] = [0u8; 128]
    let n: u64 = dash_mpd.expand_segment_template_into(
        r"$RepresentationID$/seg-$Number%04d$.m4s",
        "v1080p",
        42u64,
        180_000u64,
        6_000_000u64,
        0u64,
        mut out,
    )?

    // 4. Canonical XML round-trip
    let encoded: Vec<u8> = dash_mpd.write_mpd(mpd)?
    summary.representation_count + n + encoded.len()
}
```

## Module Layout

| File | Responsibility |
| --- | --- |
| `error.blood` | `DashMpdError` (`@derive(Copy, Eq, Show)`), `ByteSpan`, checked arithmetic, slice helpers |
| `duration.blood` | Zero-alloc `IsoDuration` (`xs:duration`) & `IsoDateTime` (`xs:dateTime`) parsers and formatters |
| `xml.blood` | Purpose-built SIMD XML 1.0 streaming scanner, entities, CDATA, QNames, fixed-stack skipper |
| `model.blood` | Complete ISO/IEC 23009-1 model, DRM/media classifiers, `SegmentTimeline` resolver, §5.3.9.4.4 URL expander |
| `parser.blood` | Recursive-descent `parse_mpd` and `@budget(max_heap_allocs: 0)` `scan_mpd_summary` |
| `writer.blood` | Canonical `MpdWriter`, `write_mpd`, and `write_mpd_string` |
| `dash_tests.blood` | Unit tests covering VOD/Live, timelines, URL templates, DRM, `SegmentBase`/`SegmentList`, entities, errors |
| `property_tests.blood` | `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property suite, and zero-trap fuzzing |

## Verification & Quality Gates

```bash
blood check
blood lint
blood test --engine vm
```

- `blood check`: `ok: check`
- `blood lint`: `ok: 0 lint findings`
- `blood test --engine vm`: `14/14` tests passing (including 4 `@budget(max_heap_allocs: 0)` zero-alloc proofs and 2 `std.Tape` property/fuzz tests).
- Purity: `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies.

## Upstream Compatibility & WASM32 Notes

Studied against `emarsden/dash-mpd-rs` (`dash-mpd 0.21.0`, MIT) and its companion pure-Rust
parser crate `emarsden/dash-mpd-core` (`dash-mpd-core 0.1.1`, MIT, split out from `dash-mpd` at
`0.21.0` so MPD parsing/serialization no longer requires `reqwest`/`tokio`/`ffprobe`). Unlike
`dash-mpd-core 0.1.1` (which pulls `chrono` with default features including `wasmbind` on
`wasm32-unknown-unknown`), Blood `dash_mpd` has **zero external dependencies** and compiles
directly to freestanding `wasm32-unknown-unknown` with **0 host imports**.

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
