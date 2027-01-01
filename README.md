# `dash_mpd` (`Blood-Libs/dash-mpd`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/dash-mpd/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/dash-mpd/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/dash-mpd@v0.1.0 --name dash_mpd`
> **Docs & Benchmarks:** [blood-libs.github.io/dash-mpd/](https://blood-libs.github.io/dash-mpd/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.349 ms | 2.699 ms | **Blood 7.74× faster** |
| WASM32 `Oz` gz | 54.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 329.3 KiB / 2200 KiB | 1935.2 KiB / 4264 KiB | -83% ELF |
| LLVM Tests | 14/14 passed (0.94s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `dash-mpd-core` 0.1.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`4860452758717666227`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 183-dash-mpd Benchmark Workload (ISO/IEC 23009-1 MPEG-DASH `.mpd` Manifest Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.349 ms/call | 2.699 ms/call | **Blood 7.74× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2200 KiB | 4264 KiB | -48% |
| **Native ELF binary** (stripped release) | 329.3 KiB | 1935.2 KiB | -83% |
| **Release build time** (cold) | 2.9s | 33.4s | 11.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.450 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 226.6 KiB / **76.9 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 120.8 KiB / **54.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=14 executed=14 passed=14 failed=0 skipped=0 refused=0` (0.94s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 7.74× faster natively** (`0.349 ms` vs `2.699 ms`) and Blood runs **100% freestanding in WASM32** (`0.450 ms`, `54.4 KiB` `Oz` gz, `0` host imports), whereas `dash-mpd-core` 0.1.1 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -83% native ELF, and -48% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
