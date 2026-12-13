# oxideav-icer

[![CI](https://github.com/OxideAV/oxideav-icer/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-icer/actions/workflows/ci.yml) [![crates.io](https://img.shields.io/crates/v/oxideav-icer.svg)](https://crates.io/crates/oxideav-icer) [![docs.rs](https://docs.rs/oxideav-icer/badge.svg)](https://docs.rs/oxideav-icer) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pure-Rust ICER -- JPL's progressive wavelet image compressor used by every
Mars surface mission since the 2003 Mars Exploration Rovers (Spirit and
Opportunity), continued on Mars Science Laboratory (Curiosity), Mars 2020
(Perseverance), and follow-on missions.

This is a **clean-room** implementation. The specification sources
consulted are the two open JPL papers: Kiely & Klimesh, "The ICER
Progressive Wavelet Image Compressor", *IPN Progress Report 42-155*
(2003) -- abbreviated `IPN 42-155` in source comments -- and, for the
hyperspectral ICER-3D pipeline, Kiely, Klimesh, Xie & Aranki, "ICER-3D:
A Progressive Wavelet-Based Compressor for Hyperspectral Images", *IPN
Progress Report 42-164* (2006) -- abbreviated `IPN 42-164`. Those two
papers are the sole sources; no other material was consulted,
paraphrased, or cross-checked.

[Engineering notes](ENGINEERING.md) cover packet order, transforms, entropy coding, segment recovery and ICER-3D.

Colour input uses co-sited 4:4:4 planes. The papers leave packet framing and bit order to individual implementations, so compatibility with a particular rover file is unverified.

## Standalone use

The crate implements the OxideAV image-crate contract
(`IMAGE_CRATE_API`) at its root and builds with
`default-features = false` — no `oxideav-core` in the tree:

```toml
[dependencies]
oxideav-icer = { version = "0.0.7", default-features = false }
```

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let bytes = std::fs::read("in.icer")?;
    if oxideav_icer::probe(&bytes) {
        let info = oxideav_icer::info(&bytes)?;          // framing only: width, height, format, frames, bit_depth
        let img  = oxideav_icer::decode(&bytes)?;        // IcerImage, native layout (Gray8 / Gray16Le / Yuv444P / Gbrp8)
        let rgba: Vec<u8> = img.to_rgba8();              // tightly packed RGBA, 4 * width bytes per row
        let (w, h) = (img.width(), img.height());

        let opts = oxideav_icer::EncodeOptions::compressed().with_segment_count(4);
        let out: Vec<u8> = oxideav_icer::encode_rgba8(w, h, &rgba, &opts)?;   // planar RGB, lossless
        std::fs::write("out.icer", out)?;
    }
    Ok(())
}
```

| Item | ICER specifics |
|---|---|
| `probe(bytes) -> bool` | Structural sniff, allocation-free (ICER has no file magic): the ICER-3D cube magic `00 00 C3 01`; or the plane container (`00 00`, tag `0..=3`, plane count matching the tag); or a 12-byte segment header whose every field is in range (non-zero sync prefix, filter id `0..=6`, `1..=6` levels, non-zero width / height, `1..=32` bit-planes, valid §V.B total / index). |
| `info(bytes) -> ImageInfo` | Header-only walk of every segment (or the 17-byte cube header): `width`, `height`, `format`, `frames` (1, or a cube's band count), `has_alpha` (always `false`), `color`, `has_icc` / `has_exif` / `has_xmp` (always `false`), plus the extras `bit_depth`, `kind` (`Segments` / `PlaneContainer` / `Cube`) and `segments` (one `SegmentMetadata` per 2-D segment). `info_with(bytes, &DecodeOptions)` applies explicit caps. |
| `decode(bytes) -> IcerImage` / `decode_with(bytes, &DecodeOptions)` | Native layout; band 0 of a cube. |
| `decode_rgb8` / `decode_rgba8` | `RgbImage { width, height, data }` / `RgbaImage` (3 / 4 bytes per pixel, alpha `255`). |
| `decode_all(bytes) -> Vec<Frame>` / `decode_all_with` | One `Frame { image, delay: None, index }` per spectral band of an ICER-3D cube (`index` = band); a one-element `Vec` for a 2-D stream. |
| `decode_from<R: Read>` | Reads to end, then `decode`. |
| `encode(&IcerImage, &EncodeOptions) -> Vec<u8>` | Writes the layout as given: `Gray8` → bare segment stream (the historical wire form), `Gray16Le` → deep plane container (tag 2 + depth byte), `Yuv444P` / `Gbrp8` → three component streams (tags 1 / 3). Never converts. |
| `encode_rgb8(w, h, &rgb, &opts)` / `encode_rgba8` | Planar RGB (`Gbrp8`) — three independent, lossless component streams; `decode_rgb8(encode_rgb8(..))` is the input exactly. **`encode_rgba8` drops alpha** (ICER has no alpha mechanism). |
| `encode_to<W: Write>` | `encode`, then write. |
| `encode_all(&[Frame], &opts)` | One frame → `encode`; two or more gray frames of equal geometry / `bit_depth` → an ICER-3D cube (`encode_icer3d` with `filter`, `wavelet_levels`, `segment_count`, `byte_budget`, `min_loss`, `interleaved_entropy`, `transform_segments` mapped onto `CubeEncodeOptions`). |
| `IcerImage` | `{ width, height, format: PixelFormat, planes: Vec<Plane>, color: ColorInfo, metadata: Metadata, bit_depth: u8 }` — no palette (ICER has none). `new` / `zeros` / `zeros_deep` / `from_rgb8` / `from_rgba8` / `with_bit_depth` validate (`Result`); `width()`, `height()`, `format()`, `bit_depth()`, `as_bytes()` (`Some` for the gray layouts), `into_raw()`, `to_rgb8()`, `to_rgba8()`, `sample()` / `set_sample()`. |
| `PixelFormat` = `IcerPixelFormat` | `Gray8`, `Gray16Le`, `Yuv444P`, `Gbrp8` — names mirror `oxideav_core::PixelFormat`. |
| `Error` = `IcerError` | `InvalidData`, `Unsupported`, `LimitExceeded`, `Io(std::io::Error)`, `Truncated`. |

The depth APIs keep their names: the segment walker (`walk_segment`,
`SegmentHeader`, `PacketHeader`), the wavelet / context / entropy
stages, the loss-tolerant `parse_icer_lenient` / `parse_icer_lenient_with`,
the cube pipeline (`encode_icer3d`, `parse_icer3d`, `parse_icer3d_with`,
`parse_icer3d_lenient`, `IcerCube`, `CubeEncodeOptions`) and the analysis
helpers (`analyze`, `psnr_db`, `ssim`, `DistortionReport`, …). The
pre-contract names (`parse_icer`, `parse_icer_with_limits`,
`parse_icer_metadata`, `encode_icer`, `DecodeLimits`, `IcerPlane`, …)
remain for one release as `#[deprecated]` wrappers.

## Framework use

The default `registry` Cargo feature pulls in `oxideav-core` and adds:

* `register(&mut RuntimeContext)` — codec factories + the `icer`
  container (probe, demuxer, muxer, `.icer` extension; also wired into
  `oxideav_meta::register_all` through `oxideav_core::register!`);
  `register_codecs(&mut CodecRegistry)` /
  `register_containers(&mut ContainerRegistry)` for one side only.
* `make_decoder(&CodecParameters)` / `make_encoder(&CodecParameters)` —
  the factories behind the registry. The `Decoder` yields one frame per
  2-D stream and one frame **per spectral band** of a cube (the same
  walk as `decode_all`); the `Encoder` needs `width` / `height` and
  reads the layout from `pixel_format` (`Gray8` / `Gray10Le` /
  `Gray12Le` / `Gray16Le` / `Yuv444P` / `Gbrp8`; without it a 1-plane
  frame is `Gray8` and a 3-plane frame `Yuv444P`).
* the frame bridge: `From<IcerImage> for VideoFrame`,
  `IcerImage::from_video_frame(&VideoFrame, &CodecParameters)` and
  `TryFrom<(&VideoFrame, &CodecParameters)>`; `to_core_pixel_format` /
  `from_core_pixel_format` map the layouts 1:1 by name, except that a
  `Gray16Le` image at exactly 10 / 12 bits is labelled with core's
  dedicated `Gray10Le` / `Gray12Le` rung (same LSB-aligned words). Any
  other depth not implied by the core format (9, 11, 13–15-bit gray, or
  a shallow cube band) rides the frame's **significant-bits**
  side-channel. **No colour signal is stamped** on frames: ICER defines
  no colour semantics and the stream carries none (see "Metadata and
  colour").

Both trait impls are thin adapters over the standalone functions — one
implementation.

### The `icer` container

`register` / `register_containers` install the `icer` container
(`container` module), so `oxideav_image::open(&ctx, "pancam.icer")` and
the CLI resolve probe → demuxer → decoder through the registry:

- **Probe.** ICER has no file magic except the ICER-3D cube's
  `00 00 C3 01` (score 100). Everything else is structural, the walk
  `info` performs: a plane container whose every segment header chains
  to the end of the buffer scores 90, a bare 2-D segment stream that
  does so 70, a plane container whose walk runs off the probe buffer (a
  stream larger than 256 KiB) 50. A bare stream that runs off the buffer
  is indistinguishable from noise (the 12-byte header plausibility alone
  accepts about a quarter of random inputs) and scores 0 without an
  `.icer` hint; the hint lifts any structural match to at least 75 and
  scores 25 alone. The sibling crates' image fixtures (467 files) and
  synthesised foreign headers are pinned to score 0.
- **Demuxer.** One video stream — `width` / `height` and the native
  layout from `info` (`Gray8` / `Gray16Le` / `Yuv444P` / `Gbrp8`,
  labelled with core's depth rung exactly as the decoder labels its
  frames: `Gray10Le` / `Gray12Le` for 10- / 12-bit deep gray, other
  depths on the significant-bits side-channel), **no colour signal**
  (ICER carries none) — and one packet holding the whole file, `pts` 0
  in a `1/1` time base. `metadata()` carries `bit_depth` and, for a
  cube, `bands`.
- **ICER-3D cubes.** A cube is one joint 3-D wavelet transform; no
  per-band bitstream exists. The cube therefore stays **one packet** and
  the registry decoder emits **one frame per spectral band** in
  `decode_all` order with `pts` = band index (band `k` of a packet with
  `pts` `p` is `p + k`). ICER has no timing: no `duration` is stamped.
  The §V.C segment election and the band walk stay in the codec.
- **Muxer.** One packet — the encoder's complete stream — is written
  verbatim. Several packets are the bands of one cube: each is decoded
  and the images go through `encode_all` (`IcerCube::from_band_images` →
  `encode_icer3d` under `EncodeOptions::default`), the mirror of the
  decoder's band walk; bands must share geometry and depth. The default
  2-D and cube encodes are lossless, so `decode_all(mux(frames)) ==
  frames` and the registry round trip `demux(mux(frames)) == frames`
  hold byte for byte on every layout.

## Supported layouts

Decode (what `decode` / `info` report):

| Wire form | `format` | `bit_depth` | planes | notes |
|---|---|---|---|---|
| bare segment stream (IPN 42-155 §IV) | `Gray8` | 8 | 1 | the historical form |
| plane container tag 2 | `Gray16Le` | 9..=16 (depth byte) | 1 | exact LSB-aligned `u16` LE samples |
| plane container tag 1 | `Yuv444P` | 8 | 3 (Y, Cb, Cr) | co-sited 4:4:4 |
| plane container tag 3 | `Gbrp8` | 8 | 3 (G, B, R) | planar RGB |
| ICER-3D cube (IPN 42-164) | `Gray8` (depth ≤ 8) / `Gray16Le` | 1..=16 (cube header) | 1 per band | `decode` = band 0, `decode_all` = every band |

Encode (`encode` writes the layout as given; `encode_rgb8` / `encode_rgba8`
produce `Gbrp8`; `encode_all` of 2+ frames produces a cube):

| `format` | wire form | lossless | notes |
|---|---|---|---|
| `Gray8` | bare segment stream | yes (any filter, no quota) | `bit_depth < 8` is written as 8-bit (the bare form has no depth field) |
| `Gray16Le` | plane container tag 2 | yes | `bit_depth` 9..=16 required (`InvalidData` otherwise) |
| `Yuv444P` | plane container tag 1 | yes | three independent component streams |
| `Gbrp8` | plane container tag 3 | yes | three independent component streams |
| cube (`encode_all`) | ICER-3D stream | yes at `min_loss` 0 without quota | gray frames only, equal geometry and `bit_depth` |

Lossy operation is progressive truncation only (`byte_budget` /
`target_bytes` / `min_loss` / `quality_target_psnr`); the transform is
reversible under all seven §II.A filters, and `decode(encode(img)) ==
img` is pinned for every layout.

## Options

`EncodeOptions` (`#[non_exhaustive]`, `Default`, every behaviour variant a
field with a `with_*` builder; start from `EncodeOptions::new()` — the
IPN 42-155 §III.D uncompressed path — or `EncodeOptions::compressed()`):

| Field | Builder | Effect |
|---|---|---|
| `uncompressed: bool` (default `true`) | `with_uncompressed`, `compressed()` | raw-sample §III.D segments vs the wavelet + bit-plane + entropy pipeline |
| `filter: WaveletFilter` (`FilterQ`) | `with_filter` | the §II.A reversible integer filter (A–F, Q) |
| `wavelet_levels: u8` (3) | `with_wavelet_levels` | dyadic decomposition levels `1..=6` |
| `bit_plane_count: u8` (8) | `with_bit_plane_count` | bit-planes coded per subband (`1..=32`) |
| `segment_count: u16` (1) | `with_segment_count`, `with_auto_segments(ChannelReliability)`, `with_center_roi` | §V row strips / §V.B transform-domain segments |
| `sync_prefix: u16` (`0xACED`) | `with_sync_prefix` | the 16-bit segment sync word (implementation-chosen per §IV) |
| `byte_budget` / `target_bytes` / `rd_pruning` | `with_byte_budget`, `with_target_bytes`, `with_rd_budget` | §VI.B byte quota (hard / soft / R-D pruned) |
| `quality_target_psnr` | `with_quality_target` | §VI.A-style quality goal by PSNR search |
| `min_loss: u8` | `with_min_loss` | §VI.A minimum-loss parameter |
| `auto_filter` / `auto_filter_rd` | `with_auto_filter`, `with_auto_filter_rd` | automatic filter selection |
| `segment_priorities` | `with_segment_priorities`, `with_center_roi` | ROI segment ordering |
| `auto_uncompressed_fallback` | `with_uncompressed_fallback` | per-segment §III.D fallback |
| `interleaved_entropy` | `with_interleaved_entropy` | §IV interleaved entropy coder instead of the arithmetic coder |
| `transform_segments` | `with_transform_domain_segments` | §V.B transform-domain segmentation |
| `priority_interleaving` | `with_priority_interleaving` | §III.A subband-priority packet schedule |

`DecodeOptions` (`#[non_exhaustive]`, `Default`, `with_*`): `max_width`,
`max_height`, `max_pixels`, `max_bytes` (`Option`, `None` = unlimited),
`strict` and the ICER extra `max_pixels_per_segment` — see "Limits".
`strict` is a documented no-op: ICER's framing has no optional leniency
(every structural rule is always enforced, and a stream cut short
mid-packet is the format's progressive design, not an error); the
loss-tolerant decode of a stream with *missing segments* is the separate
`parse_icer_lenient` depth API.

## Metadata and colour

ICER carries **no metadata and no colour signalling**: the 12-byte
segment header, the plane container and the cube header hold geometry
and coding parameters only (IPN 42-155 §IV, IPN 42-164 §II). Therefore
`Metadata { icc, exif, xmp, gamma }` is always empty on a decoded image
and the encoder cannot carry whatever a caller sets, and `ColorInfo` is
the crate's documented convention — not the format's — which is why the
`registry` adapter does not stamp it on framework frames (wave-3 ruling):

| layout | `ColorInfo` default | `to_rgb8` / `to_rgba8` |
|---|---|---|
| `Gray8`, `Gray16Le` | `range: Full` (the §III.A level shift by `2^(depth-1)` assumes samples span the whole word), `primaries: 2`, `transfer: 2`, `matrix: 0` | sample clamped to `2^bit_depth − 1`, reduced by round-half-up `(v × 255 + max/2) / max` (identity at depth 8), replicated to R = G = B |
| `Gbrp8` | same as gray | planes re-interleaved as R, G, B — exact |
| `Yuv444P` | `range: Limited` (what core's `Yuv444P` denotes), `primaries: 2`, `transfer: 2`, `matrix: 2` | BT.601 coefficients unless `color.matrix == 1` (BT.709); limited range (Y 16..235, C 16..240) unless `color.range == Full`; fixed-point 16-fraction-bit kernel, rounded, clamped |

No primaries / transfer are invented for the unspecified code points.
Alpha is always `255`; `has_alpha` is always `false`.

## Limits

Every cap in `DecodeOptions` is checked on the framing **before** any
plane or wavelet-coefficient buffer is allocated and before any inverse
DWT runs, failing with `Error::LimitExceeded`. `info` applies the same
caps as `decode`, so the policy cannot be bypassed by stopping at the
metadata stage.

| field | default | meaning |
|---|---|---|
| `max_width` / `max_height` | `None` | the 16-bit header fields already bound both to 65535 |
| `max_pixels_per_segment` (ICER extra) | 64 MPx | one segment's `width × height` — the unit the coefficient buffer and inverse DWT are sized by (a cube: `width × strip_height × bands`, or the whole cube in transform-domain mode) |
| `max_pixels` | 256 MPx | the stitched image's `width × height`, summed over row-strip segments and over the planes of a container; a cube's `width × height × bands` |
| `max_bytes` | 1 GiB | the decoder's **planned peak working set** — decoded planes plus the largest per-segment coefficient buffer and coder state (see "Memory"); not only the output |
| `strict` | `false` | no effect (see "Options") |

Why pixel caps and not only bytes: the wire format's `u16` width /
height admit `65535 × 65535 ≈ 4.29 GPx` per segment — a 12-byte header
could request a ~4 GB plane plus ~16 GB of `i32` coefficients. The
defaults sit two orders of magnitude above every published Mars-rover
Pancam / Hazcam / Mastcam-Z frame (1–2 MPx) and bound a worst-case
multi-segment image at ~1 GB. `DecodeOptions::new().unlimited()` lifts
every cap for trusted input; the `decode_segment` fuzz harness runs at a
tight 1 MPx / segment so a crafted header cannot spend tens of seconds
in a legitimate, bounded inverse DWT. The lenient decoder additionally
caps the *reconstruction geometry* it infers from a gapped
`segment_index` sequence (two tiny received strips at a huge index gap
would otherwise buy a multi-GB placeholder allocation).

## Licence

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Karpeles Lab Inc.
