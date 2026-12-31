# Changelog

All notable changes to `dash_mpd` (`Blood-Libs/dash-mpd`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Spans (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `DashMpdError` covering UTF-8 validation, XML well-formedness, mismatched tags, nesting depth limit (`64`), entity validation, ISO-8601 duration/datetime syntax, numeric/boolean parsing, integer overflow, URL template syntax, output buffer bounds, `SegmentTimeline` invariants, and writer validation.
  - Zero-copy `ByteSpan`, checked arithmetic (`checked_add_u64`, `checked_mul_u64`), and ASCII slice comparison helpers.
- **ISO-8601 `xs:duration` & `xs:dateTime` (`duration.blood`):**
  - Zero-allocation `parse_iso8601_duration` (`IsoDuration` with exact `secs` + `nanos`, overflow-checked `total_millis` / `total_nanos`, canonical `format_iso8601_duration`).
  - Zero-allocation `parse_iso8601_datetime` (`IsoDateTime` with Gregorian leap-year validation, timezone offsets `Z`/`±HH:MM`/`±HHMM`/`±HH`/omitted-UTC, exact `to_unix_seconds` / `to_unix_millis`, canonical `format_iso8601_datetime`).
- **Purpose-Built SIMD Streaming XML Scanner (`xml.blood`):**
  - Zero-dependency XML 1.0 scanner backed by `std.bytes.find_byte*` supporting comments, PIs, DOCTYPE, CDATA, single/double-quoted attributes, QName + local-name dispatch (`xmlns`, `cenc:default_KID`, `cenc:pssh`, `mspr:pro`, `dashif:laurl`, `dvb:priority`), full named & numeric XML entities (`&#dec;`/`&#xhex;` with surrogate/NUL rejection), fixed-stack zero-alloc unknown-subtree skipping, and `xs:double` (`INF`/`-INF`/`NaN`).
- **Complete ISO/IEC 23009-1 Model & Resolvers (`model.blood`):**
  - Full `Mpd`, `Period`, `AdaptationSet`, `Representation`, `ContentProtection`, `BaseUrl`, `ProgramInformation`, `Descriptor`, `EventStream`, `Event`, `SegmentTemplate`, `SegmentTimeline` (`TimelineEntry`, `ResolvedSegment`), `SegmentBase`, `SegmentList`, `SegmentUrl`, `Initialization`, `RepresentationIndex`, and `MpdSummary`.
  - `SegmentTimeline.resolve_segments` supporting implicit/explicit `@t`, positive `@r`, and negative `@r` (`-1` until next `@t` or period end).
  - Zero-allocation §5.3.9.4.4 `expand_segment_template_into` (`$$`, `$RepresentationID$`, `$Number$`, `$Time$`, `$Bandwidth$`, `$SubNumber$`, `%0Nd`/`%Nd`/`%0Nu`/`%0Nx`/`%0NX`) plus allocating `expand_segment_template`.
  - Media & DRM helpers: `AdaptationSet.is_video`, `is_audio`, `is_subtitle`, `subtitle_format`, and `ContentProtection.drm_system_name`.
- **Recursive-Descent Parser & Zero-Alloc Streaming Summary (`parser.blood`):**
  - `parse_mpd(src: [u8]) -> Mpd` direct recursive-descent parser without intermediate DOM allocation.
  - `scan_mpd_summary(src: [u8]) -> MpdSummary` single-pass zero-allocation summary scanner.
- **Canonical Writer (`writer.blood`):**
  - `MpdWriter`, `write_mpd`, and `write_mpd_string` emitting ISO/IEC 23009-1 UTF-8 XML 100% readable by both `dash_mpd.parse_mpd` and Rust `dash-mpd-core 0.1.1` / `dash-mpd 0.21.0`.
- **Verification Suite (`dash_tests.blood`, `property_tests.blood`):**
  - 14 BIR VM tests including `@budget(max_heap_allocs: 0)` proofs for `parse_iso8601_duration`, `parse_iso8601_datetime`, `expand_segment_template_into`, and `scan_mpd_summary`, `std.Tape` property round-trip tests, and zero-trap fuzzing.
