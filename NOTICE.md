# NOTICE

`dash_mpd` (`Blood-Libs/dash-mpd`) is an independent, clean-room pure Blood implementation of
ISO/IEC 23009-1 MPEG-DASH (`.mpd`) Adaptive Video Streaming Manifest parsing, streaming summary
scanning, `SegmentTimeline` resolution, §5.3.9.4.4 segment URL template expansion, and canonical
XML serialization.

## Upstream References Studied

- **Project:** `emarsden/dash-mpd-rs` (crate `dash-mpd` `0.21.0`, `473K+` downloads)
  - **Repository:** <https://github.com/emarsden/dash-mpd-rs>
  - **Commit SHA studied:** `898db9c13e7e9519b98625cac893f71959a0d385` (crates.io `0.21.0` tarball SHA-256 `4c327d1635283431c10ae0b5f23aa879e0ce854a82a377ce0149580d93f62056`)
  - **Original Author:** Eric Marsden and contributors
  - **Original License:** `MIT`
- **Companion Parser Crate:** `emarsden/dash-mpd-core` (crate `dash-mpd-core` `0.1.1`, split out from `dash-mpd` at `0.21.0` for pure XML MPD parsing & serialization)
  - **Repository:** <https://github.com/emarsden/dash-mpd-core>
  - **Commit SHA studied:** `b2b9c5802737f212e5cb31e3383d3594650d3883` (crates.io `0.1.1` tarball SHA-256 `b3d831ef2ba0beb71607b7a422f8a8df313110a23f3d10dc4e8c236f57a42cbf`)
  - **Original Author:** Eric Marsden and contributors
  - **Original License:** `MIT`

## Specifications Implemented

- **ISO/IEC 23009-1 (MPEG-DASH Media Presentation Description):**
  - Root `<MPD>` attributes (`id`, `type` `static`/`dynamic`, `profiles`, `mediaPresentationDuration`, `minBufferTime`, `minimumUpdatePeriod`, `availabilityStartTime`, `availabilityEndTime`, `publishTime`, `timeShiftBufferDepth`, `suggestedPresentationDelay`, `maxSegmentDuration`, `maxSubsegmentDuration`) and children (`BaseURL`, `Location`, `ProgramInformation`, `Period`, `UTCTiming`, `ContentProtection`).
  - `<Period>`, `<EventStream>` / `<Event>`, `<AdaptationSet>` (`Role`, `Accessibility`, `AudioChannelConfiguration`, `EssentialProperty`, `SupplementalProperty`, `ContentProtection` with CENC `@cenc:default_KID`, Widevine `<cenc:pssh>`, PlayReady `<mspr:pro>`, ClearKey `<dashif:laurl>`), and `<Representation>`.
  - Segment addressing: `<SegmentTemplate>` + `<SegmentTimeline>` (`<S t="..." d="..." r="..."/>` with positive and `-1` repeat resolution), §5.3.9.4.4 URL template expansion (`$$`, `$RepresentationID$`, `$Number%0Nd$`, `$Time$`, `$Bandwidth$`, `$SubNumber$`), `<SegmentBase>` (`indexRange`, `Initialization`, `RepresentationIndex`), and `<SegmentList>` (`Initialization`, `SegmentTimeline`, `SegmentURL`).
- **XML 1.0 & W3C XML Schema Part 2:**
  - Streaming XML scanner with comments, PIs, DOCTYPE, CDATA, QName/namespace prefixes, named & numeric character entities (`&amp;&lt;&gt;&quot;&apos;&#...;&#x...;`), UTF-8 BOM, strict nesting depth limit (`64`), `xs:duration` (`IsoDuration`), `xs:dateTime` (`IsoDateTime`), `xs:boolean`, and `xs:double` (`INF`/`-INF`/`NaN`).

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the MIT License (see `LICENSE`).
