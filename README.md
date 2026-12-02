# Tango Audio Engine

Offline BPM estimation and Argentine Tango rhythm classification.

> **Important:** Developed and evaluated using a predominantly traditional Argentine Tango DJ collection. Results were encouraging on that material, but accuracy is not guaranteed on other collections. Alternative music, unusual arrangements and historic recording quality can all affect the results. This is a decision-support tool, not an exact science.

[Downloads and releases](https://github.com/davidgoddard/tango-audio-engine/releases) · [Tanda Forge](https://github.com/davidgoddard/tanda-forge)

## From a collection to a first playlist

Tango Audio Engine estimates BPM and suggests Tango, Vals, Milonga or Review. It works locally, without sending recordings to a cloud service. The final choice belongs to the DJ.

## How can a computer hear rhythm?

![Illustration of pulses and accents](docs/rhythm-evidence.svg)

*Illustrative patterns, not measurements from actual recordings or literal classifier templates.*

A recording contains many overlapping sounds. Repeated changes in bass, midrange and higher frequencies can reveal a pulse even when the melody is complex. The spacing and grouping of accents provide clues about rhythm; tempo alone cannot distinguish Tango, Vals and Milonga.

Vals often has a triple grouping. Milonga may exhibit characteristic syncopation, while Tango can have many different accent patterns. None of these clues alone is definitive.

![Animated example of following a changing pulse](docs/pulse-animation.svg)

*An illustrative moving playhead follows unevenly spaced musical events. Live orchestras do not necessarily keep metronomic time.*

The engine combines multiple kinds of rhythmic evidence, including repetition, local timing and competing pulse interpretations, with fixed trained classification models.

```mermaid
flowchart LR
 A[Audio recording] --> B[Acoustic evidence]
 B --> C[Tempo estimation]
 B --> D[Rhythmic patterns]
 C --> E[BPM estimate]
 D --> F[Classification policy]
 F --> G[Tango / Vals / Milonga]
 F --> H[Review]
```

## Why Review matters

![Overlapping evidence illustration](docs/uncertainty.svg)

*Conceptual illustration of overlapping evidence, not a measured distribution or actual decision threshold.*

Different styles can produce similar acoustic evidence. A recording may even contain conflicting rhythmic cues. Rather than forcing a choice in every case, the engine can return Review. It can still make mistakes when it does give a style suggestion. Review is not a guarantee that every incorrect suggestion has been caught.

## What has been tested?

The development evaluation used grouped held-out predictions on the original collection to reduce overlap between related performances. The following counts are for the cap-5 decision policy:

| Evaluation subset | Recordings | Correct automatic suggestions | Review | Incorrect automatic suggestions |
|---|---:|---:|---:|---:|
| Traditional tango subset | 877 | 863 | 14 | 0 |
| Wider development collection (includes traditional subset) | 2,600 | 2,427 | 126 | 47 |

These are development-collection results, not an independent external benchmark. Historical model-development overlap may affect the estimates. Zero observed errors in one subset does not imply zero future errors. The engine does not determine whether arbitrary music is suitable for dancing.

## Tanda Forge

[Tanda Forge](https://github.com/davidgoddard/tanda-forge) is a DJ application for organising music, tandas and playlists. The optional external-engine integration is intended to help a DJ get set up quickly: enable the classifier in a compatible version of Tanda Forge, point it at the downloaded executable, and analyse a whole collection for BPM and suggested styles. Review uncertain recordings, retain human corrections, and make rapid progress towards the first playlist.

```mermaid
flowchart LR
 A[Music collection] --> B[Optional audio engine]
 B --> C[BPM and style suggestions]
 C --> D[DJ review]
 D --> E[First playlist]
```

Consult the Tanda Forge repository for integration availability and configuration instructions; integration is not claimed to be released yet.

## Downloads and installation

The first planned release is v0.52.0, for macOS Apple Silicon and Intel, Windows x64, Linux x64 and Linux ARM64. Check the [release page](https://github.com/davidgoddard/tango-audio-engine/releases) for available packages and SHA-256 checksums.

Extract the matching archive. Run the executable with `--version` to check installation. File analysis requires FFmpeg. **Tanda Forge already provides FFmpeg, so no separate FFmpeg download or installation is required when using the engine through Tanda Forge.** For standalone file analysis, supply an existing FFmpeg executable or install FFmpeg separately. No Rust, Node.js or Python is required at runtime.

```sh
./tango-audio-engine song.mp3 --policy cap-5 --ffmpeg ffmpeg
```

On Windows use the executable's .exe filename. Supply full paths where needed. Initial builds are unsigned and not notarised; consult your operating system's security guidance if blocked. Do not disable system-wide security protections.

## Licence and status

Proprietary freeware for personal and professional use, including invocation by other applications. See [LICENSE](LICENSE) for terms and the third-party notices accompanying releases. The implementation is maintained privately; this repository contains public documentation and binary distributions.

Musical energy estimation remains research and is not a supported release feature.
