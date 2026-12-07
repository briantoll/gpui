# Cassetta's patches to gpui 0.2.2

This repository is [gpui](https://github.com/zed-industries/zed/tree/main/crates/gpui)
0.2.2 exactly as published on crates.io (first commit, `Cargo.toml` as
published, registry bookkeeping files dropped), plus ten patches for
[Cassetta](https://github.com/briantoll/cassetta), one commit each, which
pins it by rev:

```toml
[patch.crates-io]
gpui = { git = "https://github.com/briantoll/gpui", rev = "<sha>" }
```

gpui is Zed Industries' work under the Apache License 2.0 (`LICENSE-APACHE`);
the patches are offered under the same terms. The version stays `0.2.2`.

1. **Variable-font weights on Linux** (2026-10-13) — below.
2. **The font fallback's last stage off on Linux** (2026-10-24) — below.
3. **The dependency trim: `image` codecs, `oo7` behind `credentials`** (2026-10-24) — below.
4. **`uniform_list` renders the items under its bottom padding** (2026-11-06) — below.
5. **SVG without text: no shaping, no system font database** (2026-12-02) — below.
6. **WebP off: `image` without `webp`** (2026-12-02) — below.
7. **taffy CSS Grid off** (2026-12-02) — below.
8. **macOS `DisplayLink`: reuse per window, stop when clean, and release on drop** (2026-12-07) — below.
9. **`Window`: drop the 1 s post-input empty-present loop** (2026-12-07) — below.
10. **macOS `MacDispatcher`: background tasks and timers at default QoS** (2026-12-07) — below.

# Patch 1: variable-font weights on Linux

## Why

On Linux, gpui 0.2.2 draws every weight of a **variable font** at the
font's default instance. Adwaita Sans (GNOME's and Omarchy's UI font) ships
as one variable file (`wght` 100–900, default 400), so `FontWeight::BOLD`
and `SEMIBOLD` drew regular. Three places lose the weight:

1. fontdb 0.16 (through cosmic-text 0.14.2) lists only a variable font's
   default instance, so `font_id()`'s best match for any weight is the
   regular face;
2. cosmic-text's `SwashCache` builds its swash scaler without variation
   coordinates (`cosmic-text-0.14.2/src/swash.rs:29-62`);
3. shaping and `glyph_metrics(&[])` use the default instance's advances.

Zed main (checked 2026-10-13, `crates/gpui_wgpu/src/cosmic_text_system.rs`)
has not fixed this either, so there was no upstream diff to port.

## The hunks (all in `src/platform/linux/text_system.rs`, plus `Cargo.toml`)

| Where | What |
|---|---|
| `Cargo.toml` | `swash = "0.2.10"` (the version cosmic-text 0.14.2 uses) as an optional Linux/FreeBSD dependency, enabled by the `wayland` and `x11` features beside `cosmic-text`. |
| `CosmicTextSystemState` | Two fields: `variable_instances: HashMap<(FontId, u16), FontId>` (each weight instance registered once) and `scale_context: swash::scale::ScaleContext` (renders instance glyphs). Initialised in `new()`. |
| `LoadedFont` | `coords: Vec<swash::NormalizedCoord>`, empty for a face's default instance; every existing constructor passes `Vec::new()`. |
| `font_id()` | After `find_best_match`, returns `state.variable_instance(font_id, font.weight)`. |
| `variable_instance()` (new) | If the matched face has a `wght` axis and the requested weight (clamped to the axis) is more than 50 from the axis default, registers a `LoadedFont` sharing the same `Arc<CosmicTextFont>` with `normalized_coords([("wght", weight)])` and returns its `FontId`. Otherwise returns the face unchanged, so static families (a real Bold file) and regular text take exactly the old path. `opsz` stays at its default. |
| `typographic_bounds()`, `advance()` | `glyph_metrics(&loaded_font.coords)` instead of `&[]`, so HVAR advances apply. |
| `raster_bounds()`, `rasterize_glyph()` | Build the same `CacheKey` as before; a default instance goes through `SwashCache` as before, an instance through `render_variable_glyph()`. |
| `render_variable_glyph()` (new) | cosmic-text's `swash_image` (same sources, `Format::Alpha`, `hint(true)`, sub-pixel offset from the key's bins) with `.normalized_coords(&coords)`. gpui's atlas caches per `RenderGlyphParams`, so each glyph renders once per size/variant. |
| `layout_line()` | cosmic-text shapes the instance with the default advances; for glyphs of an instance the loop adds `(advance(coords) − advance(default)) × size / upem` to a running `x_shift`, positions each glyph at `glyph.x + x_shift`, and widens the line by the total. Kerning from shaping is kept (only the HVAR delta is added). |

Not changed: `font_metrics()` (ascent/descent/line height stay the default
instance's, so line heights do not move with weight), fallback fonts chosen
by cosmic-text inside a run (they draw at their own default weight), macOS
and Windows text systems.

# Patch 2: the font fallback's last stage off on Linux

## Why

cosmic-text 0.14.2's `FontFallbackIter` (`src/font/fallback/mod.rs`) looks for a
face that can draw a cluster the requested font cannot in four stages: the
requested family, the script's named families (`fallback/unix.rs`), the common
families, and last **every face in the database** not in `forbidden_fallback`,
each loaded through `FontSystem::get_font` → `fontdb::make_shared_face_data`,
which maps the file, and kept in the font cache for the life of the process. A
cluster that no single face can draw never stops that walk. On Brian's library
the one title `"Alfie Silas\u{c00}"` (a Telugu combining mark on a Latin `s`:
Noto Sans Telugu has no `s`, Adwaita Sans no Telugu) mapped **all 649 font files**
of an Omarchy desktop with Noto CJK installed, the 15 Noto CJK `.ttc`
collections among them: font-file RSS 1 → 104 MiB, peak RSS 484 MiB on a
whole-library scroll, a 52 ms shape. The walk lives inside `ShapeLine::new`, so
gpui cannot memoize or cut it short from outside; the one input it reads is the
`Fallback` the `FontSystem` was built with.

## The hunks (`src/platform/linux/text_system.rs`, plus `Cargo.toml`)

| Where | What |
|---|---|
| `Cargo.toml` | `sys-locale = "0.3"` and `unicode-script = "0.5"` (the versions cosmic-text 0.14.2 builds) as optional Linux/FreeBSD dependencies, enabled by `wayland` and `x11` beside `cosmic-text`. |
| `CosmicTextSystem::new()` | `new_font_system()` instead of `FontSystem::new()`. |
| `new_font_system()` (new) | `FontSystem::new_with_fonts` step for step (the locale through `sys_locale`, `load_system_fonts`, the three default families) with `LinuxFallback` in place of `PlatformFallback`. |
| `LinuxFallback` (new) | `forbidden_fallback`: every family name in the database (each face's first name, the families with most faces first), leaked once, so the last stage loads nothing; faces added later with `add_fonts` are not on it. `script_fallback`: cosmic-text's list, else the installed `Noto Sans <Script>` then `Noto Serif <Script>`, resolved once from the family names (no file opened). `common_fallback`: cosmic-text's list plus `Noto Sans Symbols 2` (cosmic-text's `Noto Sans Symbols2` matches no installed name), `Noto Sans Math`, `Noto Music` and the locale's Noto Sans CJK family (fullwidth forms and CJK punctuation in Latin text). |
| `noto_script()` (new) | The script a Noto family name stands for: `Tai Le` → `Tai_Le`, `PhagsPa` → `Phags_Pa`, `NKo` → `Nko`, Noto's four abbreviations (`EgyptHiero`, `ImpAramaic`, `InsPahlavi`, `PsaPahlavi`); weights and variants (`Telugu Black`, `Arabic UI`) match nothing. A unit test. |

## Measured (Cassetta's harness, the headless output, 2026-10-24)

| | stock fallback | patch 2 |
|---|---|---|
| Songs scroll of the 62,643-song library: font files mapped | 649 (15 `.ttc`) | 11 (1 `.ttc`) |
| … their resident size | 104 MiB | 3.6 MiB |
| … peak RSS | 484 MiB | 317 MiB |
| slowest single `ShapeLine::new` | 52 ms (`Alfie Silas\u{c00}`) | under 4 ms |
| lines left with a `.notdef` glyph | 1 (that title) | the same 1 |

A fixture of 15 titles mixing Han, Hiragana, Katakana, Hangul, Cyrillic, Arabic,
Hebrew, Thai, emoji, fullwidth forms, Symbols 2, Musical Symbols, Ol Chiki,
Cham, Balinese, Phags-pa and N'Ko renders every one of them, and the captures
match the stock build's except ♩ and ∮ (drawn from a named common family now,
not the first face the walk reached).

## What it gives up

A character that no named family covers, but that some other installed face
does (a Nerd Font's private-use icons, a script with neither a cosmic-text list
nor a `Noto Sans <Script>` family), draws as `.notdef` instead of being found
by the walk. On the desktop measured, no character in the library is such a
case.

# Patch 3: the dependency trim

## Why

Two of gpui 0.2.2's dependencies carry far more than gpui uses, and Cargo
features cannot turn them off from the consumer's side. `image` comes with its
default features: every format it knows (AVIF, DDS, EXR, farbfeld, HDR, ICO,
PNM, QOI, TGA, TIFF beside the five gpui opens) and rayon. `oo7` (the Secret
Service keyring behind `read_credentials` / `write_credentials` /
`delete_credentials`) is an unconditional Linux dependency and brings a second
`ashpd` (0.12, next to gpui's own 0.11) and a crypto stack; an app that never
stores credentials still links it.

## The hunks (`Cargo.toml`, `src/platform/linux/platform.rs`)

| Where | What |
|---|---|
| `Cargo.toml` `[dependencies.image]` | `default-features = false`, `features = ["bmp", "gif", "jpeg", "png", "webp"]`: what gpui decodes. `img()` (`elements/img.rs`) sniffs bytes with `guess_format` and decodes GIF and WebP with their own animation decoders (`GifDecoder`, `WebPDecoder`), any other format through `load_from_memory_with_format`; `Image::to_image_data` (`platform.rs`, clipboard and `Image` sources) decodes PNG, JPEG, WebP, GIF and BMP (and SVG through resvg, not `image`). The Linux cursor paths (`wayland-cursor`, xcursor) do not use `image`. |
| `Cargo.toml` `[features]` | `credentials = ["dep:oo7"]`, **off by default**. Upstream parity is this feature on. |
| `Cargo.toml` `oo7` | `optional = true`. |
| `platform/linux/platform.rs` | `KEYRING_LABEL` and the three `oo7` methods behind `#[cfg(feature = "credentials")]`; without it `read_credentials`, `write_credentials` and `delete_credentials` return `Err("gpui built without the credentials feature")`. |

What it gives up without `credentials`: the keyring. With these codecs, an
`img()` or clipboard image in TIFF, ICO, AVIF, QOI, TGA, PNM, HDR, EXR, DDS or
farbfeld fails to decode (the error path every unknown format already takes);
`Img::extensions()` still lists them (upstream's list, unchanged).

## Measured (Cassetta's shell, release with fat LTO, stripped, aarch64, 2026-10-24)

| | before (patch 1) | patches 2 and 3 (patch 2 adds no crate: cosmic-text already links `sys-locale` and `unicode-script`) |
|---|---|---|
| `cassetta-shell` file size | 25,653,360 B | 22,905,728 B (−2.75 MB, −10.7 %) |
| `.text` (cargo bloat) | 18.9 MiB | 16.5 MiB |
| zvariant / zbus / image / exr / image-webp / oo7 / tiff / ashpd | 1.2 MiB / 743 / 499 / 290 / 247 / 253 / 143 / 233 KiB | 429 / 635 / 268 / – / 247 / – / – / 183 KiB |
| `cargo tree -d` | two `ashpd` (0.11, 0.12), two `rand` | one `ashpd`, one `rand` |

# Patch 4: `uniform_list` renders the items under its bottom padding

## Why

`uniform_list` treats its two vertical paddings differently. The first visible
item is found from the scroll offset plus the top padding, so an item scrolled
up under the top padding is still rendered; the last visible item is found from
the *padded* height alone, so items scrolled under the bottom padding are not
rendered at all, although the content mask the items paint under is the
element's full bounds. The bottom padding is therefore a dead strip of the
element's background rather than part of the scroll port that content passes
through, which is what padding on a scrolling box means everywhere else (and
what the top padding already does here).

Cassetta's Songs list pads its bottom by the floating player bar's clearance
(83 px) so the last row stops above the bar at the end of the list. Mid-list,
that padding cut three rows out from under the bar and the bar sat on a blank
band instead of floating over the rows (its Albums grid, padded 18 px with
~200 px rows, escaped by rounding: the row crossing the padded bottom is still
rendered and paints through). Seen 2026-11-06, Brian's dogfood.

## The hunk (`src/elements/uniform_list.rs`, `prepaint`)

| Where | What |
|---|---|
| `last_visible_element_ix` | `(-scroll_offset.y + padded_bounds.size.height + padding.bottom) / item_height`, ceiled: the bottom padding joins the visible height, as `padding.top` already joins the offset for `first_visible_element_ix`. Nothing else changes: the content size, the scroll clamp (the last item still ends `padding.bottom` above the padded bottom), the item origins and the content mask are as published. |

What it costs: a list with bottom padding renders up to `ceil(padding.bottom /
item_height)` more items per frame, which is what the top padding already
costs. A list whose bottom padding was relied on as a blank band under its
rows gets rows there; none of Cassetta's does.

# Patch 5: SVG without text

## Why

gpui 0.2.2 builds `resvg` with `text`, `system-fonts` and `memmap-fonts`, and
`SvgRenderer::new` hands usvg a font resolver over a database of every
installed font (loaded once, on the first SVG with text). That links a text
shaper (`rustybuzz`), a font parser (`ttf-parser`), `fontdb` and usvg's text
layout into every gpui app, to draw `<text>` inside SVG files. gpui draws
SVGs as monochrome icons (`svg()`), and Cassetta's icons carry no text: its
shell has a test that fails if any bundled or hand-drawn icon gains a text
element.

## The hunks (`Cargo.toml`, `src/svg_renderer.rs`)

| Where | What |
|---|---|
| `Cargo.toml` `[dependencies.resvg]` | `features = []` (was `text`, `system-fonts`, `memmap-fonts`); `default-features = false` as before. |
| `SvgRenderer::new` | `usvg::Options::default()`; the `FONT_DB` `LazyLock` and the font resolver closure are gone, and `LazyLock` leaves the imports. |

What it gives up: an SVG's `text`, `tspan` and `textPath` elements are
skipped by usvg's converter (the `EId::Text` arm is compiled out), so the
rest of the drawing renders and the text does not. Nothing fails. gpui's
other text (every `div` label) is the platform text system's and is
unchanged.

## Measured (Cassetta's shell, release with fat LTO, stripped, aarch64, 2026-12-02)

| | before (patch 4) | patch 5 |
|---|---|---|
| `cassetta-shell` file size | 31,517,664 B | 30,656,944 B (−860,720, −2.7 %) |
| linked image (linker map, symbols kept) | 31,028,223 B | 30,198,851 B (−829,372) |
| `rustybuzz` / `ttf_parser` / `fontdb` (map) | 240,405 / 102,820 / 21,960 B | – / – / – |

Every one of Cassetta's 88 icons (44 SVG files, 44 hand-drawn) renders
byte-identical through resvg 0.45.1 with and without text, at 1×, 2× and 4×;
an SVG with a `text` element loses its glyphs, as expected.

# Patch 6: WebP off

## Why

Patch 3 kept every codec gpui opens, WebP among them: `image`'s `webp`
feature links `image-webp` (~255 KB in Cassetta's shell). Cassetta draws
no WebP: its icons are SVG, and album art reaches `img()` only as the
JPEG thumbnails its own worker writes. A read-only scan of its owner's
library found no WebP cover among 63,019 songs (BMP and GIF covers exist,
so those codecs stay). Cassetta refuses a WebP where one could come in
(Get Info's art drop, import notes, the embed commands).

## The hunks (`Cargo.toml`, `src/elements/img.rs`)

| Where | What |
|---|---|
| `Cargo.toml` `[dependencies.image]` | `features = ["bmp", "gif", "jpeg", "png"]` (`webp` dropped). |
| `elements/img.rs` | The `ImageFormat::WebP` arm (its `WebPDecoder` animation path) and the `webp::WebPDecoder` import are gone: a WebP falls through to `load_from_memory_with_format`, which returns `image`'s unsupported-format error, the path every unknown format takes. |

What it gives up: an `img()` WebP, animated or not, fails to decode.
`Image::to_image_data` (`platform.rs`, clipboard and `Image` sources)
still names `ImageFormat::Webp`; it compiles and returns the same error
at run time. `Img::extensions()` still lists `webp` (upstream's list).

## Measured (Cassetta's shell, release with fat LTO, aarch64, 2026-12-02)

| | before (patch 5) | patch 6 |
|---|---|---|
| `cassetta-shell` file size, stripped | 30,644,712 B | 30,297,544 B (−347,168) |
| linked image (linker map, symbols kept) | 30,196,047 B | 29,842,739 B (−353,308) |
| `image_webp` / `image` (map) | 255,196 / 259,301 B | – / 229,057 B |

# Patch 7: taffy CSS Grid off

## Why

gpui 0.2.2 depends on `taffy = "=0.9.0"` with its default features, which
include `grid` (CSS Grid layout and the `grid` crate) and
`detailed_layout_info`. Cassetta uses flexbox and block layout only:
nothing in `crates/shell` or `crates/ui` calls `.grid()`, sets
`Display::Grid`, or references `grid_cols`, `grid_rows`, `GridLocation`,
or `GridPlacement`.

## The hunks (`Cargo.toml`, `src/style.rs`, `src/styled.rs`, `src/geometry.rs`, `src/taffy.rs`)

| Where | What |
|---|---|
| `Cargo.toml` `[dependencies.taffy]` | `default-features = false`, `features = ["std", "taffy_tree", "flexbox", "block_layout", "calc", "content_size"]` (`grid` and `detailed_layout_info` dropped). |
| `src/style.rs` | `Display::Grid` variant and `From<Display>` arm, `Style::{grid_cols, grid_rows, grid_location}` fields and defaults, and `StyleRefinement::grid_location_mut` removed. |
| `src/styled.rs` | `Styled::{grid, grid_cols, grid_rows, col_start, col_start_auto, col_end, col_end_auto, col_span, col_span_full, row_start, row_start_auto, row_end, row_end_auto, row_span, row_span_full}` removed. |
| `src/geometry.rs` | `GridLocation`, `GridPlacement`, `From<GridPlacement> for taffy::GridPlacement`, and the `TaffyGridLine`/`TaffyGridSpan`/`Range` imports removed. |
| `src/taffy.rs` | `to_grid_line`, `to_grid_repeat`, the four `grid_*` fields in `ToTaffy<taffy::style::Style> for Style`, and the `Range` import removed. |

What it gives up: gpui's CSS Grid layout API (`Display::Grid`,
`Styled::grid()`, `grid_cols`/`grid_rows`, `col_*`/`row_*`,
`GridLocation`, `GridPlacement`). Flexbox and block layout are unchanged.

## Measured (Cassetta's shell, release with fat LTO, stripped, aarch64, 2026-12-02)

| | before (patch 6) | patch 7 |
|---|---|---|
| `cassetta-shell` file size, stripped | 15,989,200 B | 15,807,424 B (−181,776, −1.1 %) |

# Patch 8: macOS `DisplayLink` reuse, stop when clean, and release on drop

## Why

On macOS, gpui 0.2.2 runs a `CVDisplayLink` non-stop at the display's refresh
rate (up to 120 Hz on ProMotion) whenever the window is visible, even when
nothing is dirty and no frame callbacks are pending. On Cassetta's energy
baseline (`docs/ENERGY_BASELINE.md`), `CVDisplayLink` was the busiest idle
thread while visible (+0.5–0.65 % CPU and +255–265 context switches/s over
minimised).

In addition, `MacWindowState::stop_display_link` dropped `self.display_link`
on every occlusion change, screen change, `displayLayer:`, and
`windowDidBecomeKey:` after the first, while `DisplayLink::drop` called
`std::mem::forget(self.display_link.take())` and cancelled `frame_requests`
without `dispatch_release` (after `stop()` had suspended the dispatch source).
Measured with `/usr/bin/heap` across 15 `File ▸ Close` / `Window ▸ Cassetta`
cycles, `CVDisplayLink` allocations grew from 1 (1,536 B) to 22 (33,792 B).

## The hunks (`build.rs`, `src/platform.rs`, `src/platform/mac/display_link.rs`, `src/platform/mac/window.rs`, `src/window.rs`)

| Where | What |
|---|---|
| `build.rs` | `dispatch_release` added to `generate_dispatch_bindings()`, unused `dispatch_suspend` dropped. |
| `src/platform/mac/display_link.rs` | `frame_requests` is resumed once on creation (never left suspended); `DisplayLink` tracks `display_id` and `running`, updates displays in place with `CVDisplayLinkSetCurrentCGDisplay`, and merges one immediate main-queue frame request on a cold `running: false -> true` start so the first frame after idle draws on the current turn instead of waiting ~1 vsync for CoreVideo's IO thread to spin up. `Drop` stops the link, cancels `frame_requests`, and defers `CVDisplayLinkRelease` + `dispatch_release` 50 ms on the main queue so CoreVideo's background thread finishes unwinding without racing or leaking. |
| `src/platform.rs`, `src/window.rs` | `PlatformWindow` gains default-no-op `request_frame_waker`, `frame_completed_callback`, and `set_needs_frame`. `WindowInvalidator` calls the waker on `dirty: false -> true` transitions (`cx.notify`, `window.refresh`, `cx.refresh_windows`); `Window::on_next_frame` (and `request_animation_frame`) wakes when `next_frame_callbacks` becomes non-empty; `on_request_frame` skips `App::update_window` on empty ticks and reports `(did_work, has_pending_frame)` at the end of each tick. |
| `src/platform/mac/window.rs` | One `DisplayLink` is reused for the life of `MacWindow` across occlusion, screen, key-status, and `displayLayer:` transitions, and paused after `IDLE_FRAMES_BEFORE_STOP` (3) consecutive empty vsyncs (~25 ms at 120 Hz) so trackpad scroll/drag gestures never thrash `CVDisplayLinkStop`/`Start` between HID packets. |

## Measured (Cassetta's shell, release, M1 Max ProMotion, 2026-12-07, combined with Patches 9–10)

| | before (patch 7, on `b9f27d2`) | patches 8–10 |
|---|---|---|
| Visible idle CPU % / context switches/s (`top -d`, 32 s) | ~1.0 % / ~670 csw/s (1.2 % / 792 before `#70`) | **0.3 % (0.1 % in gate bench) / 408 csw/s** (matches minimised 0.2 % / 407 csw/s) |
| Visible playing CPU % / context switches/s | 6.3–7.6 % / ~1,190 csw/s | **6.5–6.6 % (4.9 % in gate bench) / 899–919 csw/s** |
| `CVDisplayLink` heap instances across 15 close/reopen cycles (`heap`) | 1 → 22 (1,536 → 33,792 B, +21 leaked) | **1 → 1 (1,536 → 1,536 B, 0 leaked)** |
| Cold-wake search `key→render` overhead above `filter` (`--bench-search=love`, 400 ms idle gaps) | +0.06 to +3.04 ms | **+0.09 to +0.13 ms** |
| Songs / Albums 600-frame scroll `p50` | 8.33 / 8.33 ms | **8.34 / 8.32 ms** |

# Patch 9: `Window`: drop the 1 s post-input empty-present loop

## Why

In `Window::new` (`src/window.rs`), gpui 0.2.2 kept `needs_present` true for
1 full second after window creation (`last_input_timestamp = Instant::now()`)
and after every `PlatformInput` dispatched while the window is active—including
passive `MouseMove` events (`setAcceptsMouseMovedEvents_(YES)`). Upstream Zed's
comment gave the reason: *"Keep presenting the current scene for 1 extra second
since the last input to prevent the display from underclocking the refresh
rate"* (keeping Apple ProMotion displays pinned at 120 Hz between ~200 ms
typing pauses in a code editor).

On macOS, `window.present()` calls `MetalRenderer::draw(&rendered_frame.scene)`,
which acquires a `CAMetalDrawable`, uploads every primitive in the scene to an
instance buffer, encodes a full Metal render pass, and commits a command buffer
on every vsync (120 full Metal passes for every cursor nudge or click).

Cassetta is a music player: continuous gestures (trackpad scroll, momentum
fling, scrollbar/splitter drag, live resize, `request_animation_frame`) dirty
the window on every vsync and hold ProMotion at 120 Hz (`scroll_p50_ms` = 8.34,
`albums_p50_ms` = 8.32 ms), while Patch 8's immediate main-queue merge draws
the first frame after an idle pause in ~0.1 ms without keeping the GPU and
display link spinning for a trailing second.

## The hunks (`src/window.rs`)

| Where | What |
|---|---|
| `Window`, `Window::new`, `Window::dispatch_event` | `last_input_timestamp` and the 1 s `active && last_input_timestamp.elapsed() < Duration::from_secs(1)` presentation keepalive are removed; `dispatch_event` requests a frame when `needs_present` was set (`dispatch_key_event`), while view invalidations and `on_next_frame` wake via Patch 8. |

# Patch 10: macOS `MacDispatcher` QoS

## Why

gpui 0.2.2's `MacDispatcher::dispatch` and `dispatch_after`
(`src/platform/mac/dispatcher.rs`) submitted every background executor task and
every timer to `dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_HIGH, 0)`
(`QOS_CLASS_USER_INITIATED`), scheduling cover-art JPEG decodes and timer
wakeups on Apple Silicon P-cores at high priority alongside the main UI thread.

## The hunks (`build.rs`, `src/platform/mac/dispatcher.rs`)

| Where | What |
|---|---|
| `build.rs` | `DISPATCH_QUEUE_PRIORITY_DEFAULT` replaces `DISPATCH_QUEUE_PRIORITY_HIGH` in `generate_dispatch_bindings()`. |
| `MacDispatcher::dispatch`, `MacDispatcher::dispatch_after` | Both use `DISPATCH_QUEUE_PRIORITY_DEFAULT` (`QOS_CLASS_DEFAULT`), below `USER_INTERACTIVE` / `USER_INITIATED` so background decodes and timers do not compete with the main UI thread, without utility-QoS starvation when all cores are busy (e.g. during BPM import) or utility timer-coalescing slack. |

Launch and scroll benchmarks hold (`warm_first_frame_ms` 337.5 → 306.5 ms;
Songs/Albums `paint_p99` 3.13 / 1.89 ms vs 4.0 ms budget).

# On the next gpui bump

Start a fresh branch `cassetta-<version>` from the verbatim published crate and
re-check each patch against upstream first (`gpui_wgpu/src/cosmic_text_system.rs`
in Zed main now holds the Linux text system), one commit per patch kept:

1. Variable weights: grep for `normalized_coords`, `variations` or `wght`. If
   upstream applies variable weights, drop the patch; else re-apply its hunks.
2. The fallback: check which cosmic-text the new gpui builds. If its
   `FontFallbackIter` no longer loads every face to test coverage (a
   codepoint-coverage check before `get_font`, or a bounded last stage), drop
   the patch; else re-apply it, re-reading cosmic-text's `new_with_fonts` so
   `new_font_system()` still builds the same database. Re-measure: the
   Songs scroll's mapped font files (`/proc/<pid>/maps`) on a desktop with
   Noto CJK installed.
3. The trim: compare the new manifest's `image` features and its
   `read_credentials` / `write_credentials` / `delete_credentials` with this
   patch's. If upstream already depends on `image` without default features
   and makes `oo7` optional, drop the patch; else re-apply it, re-reading
   `elements/img.rs` and `Image::to_image_data` for the codecs gpui opens
   (a new decoder there needs its feature).
4. The bottom padding: read `last_visible_element_ix` in
   `elements/uniform_list.rs`. If upstream counts `padding.bottom` into the
   visible height (or clips items to the padded bounds and scrolls content
   through the padding some other way), drop the patch; else re-apply the
   hunk and re-check Cassetta's Songs list mid-scroll under the player bar.
5. SVG without text: re-apply both hunks unless upstream already makes
   resvg's text optional. Check that the new `svg_renderer.rs` reads no
   font database elsewhere (`fontdb`, `load_system_fonts`) and that
   `cargo tree -p gpui -e features` shows no `resvg/text`.
6. WebP off: re-apply both hunks unless the consumer then wants WebP. If
   upstream's `img.rs` gains another WebP path, take it out too, and
   check `cargo tree -p gpui -e features` shows no `image/webp`.
7. taffy CSS Grid off: re-apply all five hunks unless Cassetta begins
   using CSS Grid. Check `cargo tree -p gpui -e features` shows no
   `taffy/grid` or `taffy/detailed_layout_info`.
8. macOS `DisplayLink` reuse, stop-when-clean, and drop release: check whether
   upstream has switched macOS to `CADisplayLink` or demand-driven frame
   scheduling and stopped `mem::forget`ting `DisplayLink`. Re-verify with
   `heap` across close/reopen cycles (`CVDisplayLink` stays at 1) and visible
   vs minimised idle `csw/s`.
9. Post-input empty presents: check `on_request_frame` in `src/window.rs` for
   `last_input_timestamp`; drop it again unless upstream already made it
   opt-in or replaced it with `CADisplayLink` `preferredFrameRateRange`.
10. `MacDispatcher` QoS: check `src/platform/mac/dispatcher.rs`; keep background
    tasks and timers at default priority (`DISPATCH_QUEUE_PRIORITY_DEFAULT`)
    unless upstream already routes `TaskLabel`/QoS off `DISPATCH_QUEUE_PRIORITY_HIGH`.

If no patch is left, drop the fork.
