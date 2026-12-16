# PCB README renders: published examples, composition, camera, post-processing

Scope: kicad-cli `pcb render` (KiCad 8.99/9/10) and KiBot `render_3d`. 13 tool calls. Nothing here was rendered or measured locally.

## Which projects publish kicad-cli render commands, and what values do they use?

### Takeaway
Very few repos publish exact commands. The ones found all use `--rotate '-45,0,45'` (the isometric example from KiCad's own help text), with zoom from 0.62 to 1.4. The repos that look good also crop and re-pad the image afterwards instead of trusting kicad-cli's framing.

### Cited Findings
- KiCad's own help text for `--rotate` reads: "Rotate board, format 'X,Y,Z' e.g.: '-45,0,45' for isometric view". — [KiCad source, command_pcb_render.cpp](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)
- dsa-t (KiCad developer), 8 Mar 2024: `kicad-cli pcb render --floor --zoom 1.4 --rotate '-45,0,45' -o render.png video.kicad_pcb` — [KiCad forum, Post-V8 news thread](https://forum.kicad.info/t/post-v8-new-features-and-development-news/48614)
- jericho-adler PR: `kicad-cli pcb render -w 2400 -h 2400 --quality high --perspective --rotate '-45,0,45' --zoom 0.62 "PCB Files/Passthrough_HarnessBox_Final.kicad_pcb"`. The render was then "cropped to the board and re-padded". Margins were set to about 8 % (sides) and 7 % (top) of the frame, giving a 1992 x 1573 px image on a transparent background. This was done to match a sister board's README image. The board is 73 x 43 mm. — [GitHub PR #1, volvo-polestar-passthrough-harness-box](https://github.com/jericho-adler/volvo-polestar-passthrough-harness-box/pull/1)
- arturo182 gist (turntable video): `kicad-cli pcb render --rotate "$ROTATE_X,$ROTATE_Y,$ROTATE_Z" --zoom $ZOOM -w $WIDTH -h $HEIGHT --background opaque ...` with X=0, Z=45, Y stepped by -3° per frame, ZOOM=0.7, 1080 x 1080. The frames are joined with ffmpeg libx264 yuv420p at 30 fps. — [gist](https://gist.github.com/arturo182/57ab066e6a4a36ee22979063e4d5cce1)
- rjwalters/kicad-tools issue: `--side front` is an edge view (it gave an 867 x 48 px sliver). The proposed fix is `--side top --rotate '-70,0,0' --perspective` (and `--side bottom --rotate '70,0,0'`), with `--floor` optional and `--quality high`. The author says the angles still need tuning. — [GitHub issue #3702](https://github.com/rjwalters/kicad-tools/issues/3702)
- linalinn/kicad-render GitHub Action renders top/bottom PNGs (and optionally a rotating GIF/MP4) on each push. Its example hook adds `--quality high`, `-w 2000`, `-h 2500`, `--zoom 2` through `KICAD_CLI_OPTIONAL_ARGS`, plus the action input `background: transparent`. — [linalinn/kicad-render README](https://github.com/linalinn/kicad-render); covered in [Hackaday, 4 May 2024](https://hackaday.com/2024/05/04/giving-your-kicad-pcb-repository-pretty-pictures)
- Hackaday commenters reported poor framing ("about half the image was empty background") because of a zoom-to-fit issue, so the images needed manual cropping. — [Hackaday comments](https://hackaday.com/2024/05/04/giving-your-kicad-pcb-repository-pretty-pictures)
- Shell quoting trap: `--rotate '-45,0,45'` gave "Unknown argument: -45,0,45" for one user. dsa-t suggested `--rotate "'-45,0,45'"` or `--rotate \'-45,0,45\'`, depending on the shell (Nov 2024). — [KiCad forum](https://forum.kicad.info/t/automatic-generation-of-images-of-the-3d-model/56163)

### Inferences
- `-45,0,45` is the community default only because it appears in KiCad's help text. No source argues that it is the best angle.
- Since kicad-cli's auto-framing leaves empty space, the common pattern is to render oversized with a lower zoom, then crop to content and pad back to a fixed margin in post-processing.

### Gaps
- No high-profile hardware repo (for example from a large OSHW vendor) was found that publishes its kicad-cli render line. Most use KiBot or an action wrapper.
- No published example uses explicit `--light-*` values.

## KiBot render_3d: options and defaults

### Takeaway
KiBot's quality comes mainly from three things: auto-crop (an ImageMagick trim), a fixed colour palette, and optional ray tracing. By default KiBot is not configured for a hero shot. The default view is top, with no rotation, no ray tracing and no auto-crop.

### Cited Findings
Defaults (Render3DOptions page) — [KiBot docs](https://kibot.readthedocs.io/en/latest/configuration/outputs/Render3DOptions.html):
- `ray_tracing: false` ("better quality but slower")
- `auto_crop: false` (removes the empty space around the board and sets background2 = background1)
- `transparent_background: false` (PNG only). On KiCad ≤9 this is done by chroma key with `transparent_background_color: '#00ff00'`, `transparent_background_fuzz: 15` (%)
- `view: 'top'`, `zoom: 0` (steps), `move_x/move_y: 0`
- `rotate_x/y/z: 0` in 10° steps. `rotate_degrees` (KiCad 10+ CLI only) switches these to degrees.
- `orthographic: false`
- `background1: '#66667F'`, `background2: '#CCCCE5'` (gradient)
- `width: 1280`, `height: 720` ("approximate")
- Colours: `solder_mask '#208b47'`, `silk '#d5dce4'`, `copper '#8b898c'`, `board '#332B16'`, `solder_paste '#808080'`
- `realistic: true`. `force_stackup_colors: false` (set true for colours like the KiCad GUI)
- `download: true` and `download_lcsc: true` (fetch missing 3D models from the KiCad GitLab repo and from LCSC)
- `use_cli: true` (KiCad 10+, "recommended for 10.0.5 or newer"). `pivot_x/y/z` and `show_copper_*`, `show_references`, `show_values` are KiCad 10+ CLI only.
- `highlight`, `highlight_padding: 1.5` mm. `no_virtual`, `no_smd`, `no_tht`, `show_components: 'all'`.
- `enable_crop_workaround: false` (a two-pass crop for some ImageMagick versions)

Other KiBot notes:
- The render_3d page says the Blender Export output gives "better quality and less dependent of the KiCad version". — [KiBot render_3d](https://kibot.readthedocs.io/en/latest/configuration/outputs/render_3d.html)
- The Render3DOptions page lists no light options.

### Inferences
- In KiBot, a hero shot needs these overrides: `ray_tracing: true`, `auto_crop: true`, `transparent_background: true` (or a flat background), and `rotate_x`/`rotate_z` (for example -4 and 4 steps, which is about -40°/40°).
- The fixed colour palette (green mask, light-grey silk) is part of what makes KiBot renders look consistent between boards.

### Gaps
- The KiBot Blender export options page URL returned 404, so its camera, light and sample defaults were not collected.

## Camera angle, isometric framing, aspect ratio for 121.5 x 57.6 mm

### Takeaway
Published examples use a tilt of -45 to -70° about X, and either a 45° yaw about Z (a three-quarter corner view) or 0° (a straight-on oblique view). Perspective is used in the repo that looks the most polished. No source gives guidance specific to long boards.

### Cited Findings
- KiCad's isometric example: `-45,0,45`. — [KiCad source](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)
- An oblique view without yaw: `--rotate '-70,0,0' --perspective` gave 1273 x 320 px for a long board (aspect about 4:1). — [kicad-tools #3702](https://github.com/rjwalters/kicad-tools/issues/3702)
- With equal margin fractions, a more elongated board (73 x 43 mm) rendered taller (1573 px vs 1376 px at the same width) than a 115 x 75 mm board in the `-45,0,45` view. The rotated silhouette changes the aspect ratio. — [jericho-adler PR](https://github.com/jericho-adler/volvo-polestar-passthrough-harness-box/pull/1)
- kicad-cli defaults: orthographic projection, `--zoom 1`, 1600 x 900, `--side top`, `--quality basic`. — [KiCad 9 CLI docs](https://docs.kicad.org/9.0/en/cli/cli.html); [KiCad source](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)

### Inferences (not sourced)
- 121.5 x 57.6 mm has an aspect of about 2.1:1. At yaw 45°, the board's diagonal sets the image width, so the silhouette gets closer to square. At yaw 20–30°, the long edge stays dominant, giving a wider image that suits a README column. This needs testing.
- A practical approach is to render a square canvas (for example 3200 x 3200) at a lower zoom so nothing clips, then crop to content and pad.

### Gaps
- No source compares orthographic and perspective for README renders, or recommends a specific margin. The only published margin is 7–8 % (jericho-adler).

## Background: transparent vs grey vs gradient, GitHub light/dark

### Takeaway
A transparent PNG is the most common choice. Its problem on GitHub is dark mode: one author notes that transparency looks black there. The official fix is a `<picture>` element with `prefers-color-scheme`, but the GitHub mobile apps always report light mode.

### Cited Findings
- kicad-cli `--background`: `default` (transparent for PNG, opaque for JPEG), `transparent`, or `opaque`. — [KiCad 9 CLI docs](https://docs.kicad.org/9.0/en/cli/cli.html)
- The author chose a transparent background and noted that it shows as black on GitHub's dark theme. — [jericho-adler PR](https://github.com/jericho-adler/volvo-polestar-passthrough-harness-box/pull/1)
- Early kicad-cli builds had broken transparency (linked KiCad issue). — [Hackaday comments](https://hackaday.com/2024/05/04/giving-your-kicad-pcb-repository-pretty-pictures)
- KiBot on KiCad ≤9 builds transparency by chroma key (`#00ff00`, 15 % fuzz). The docs warn that board regions can turn transparent if the key colour is too close to them. — [KiBot docs](https://kibot.readthedocs.io/en/latest/configuration/outputs/Render3DOptions.html)
- GitHub supports `<picture><source media="(prefers-color-scheme: dark)" srcset=...><img src=...></picture>` in Markdown (announced May 2022). — [GitHub changelog](https://github.blog/changelog/2022-05-19-specify-theme-context-for-images-in-markdown-beta/); [GitHub blog](https://github.blog/developer-skills/github/how-to-make-your-images-in-markdown-on-github-adjust-for-dark-mode-and-light-mode/)
- The GitHub Android/iOS apps always return light for prefers-color-scheme. — [DEV Community (srbhr)](https://dev.to/srbhr/how-to-display-different-images-for-github-light-mode-and-dark-mode-edg)
- `--floor` "Enables floor, shadows and post-processing, even if disabled in quality setting". — [KiCad source](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)

### Inferences
- A green board with light silk on a transparent background shows up on both GitHub themes. The risk is dark edges, dark connectors and the shadow. A floor shadow baked into a transparent PNG may look like a grey smudge on dark mode. This was not checked.

### Gaps
- No source showed how a `--floor` shadow composites on a transparent background.

## Resolution, supersampling, crop, formats

### Takeaway
No PCB-specific source recommends rendering at 2x and downscaling. The general principle is sourced, and the published pattern is a large render (2000–2400 px) followed by crop and pad. KiCad's ray tracer already anti-aliases by default.

### Cited Findings
- The KiCad ray tracer defaults to `raytrace_anti_aliasing: true` and `raytrace_post_processing: true`. — [KiCad source, eda_3d_viewer_settings.cpp](https://docs.kicad.org/doxygen/eda__3d__viewer__settings_8cpp_source.html)
- Supersampling means rendering at a higher resolution than the target and filtering down. — [Unigine docs](https://developer.unigine.com/docs/latest/principles/render/antialiasing/supersampling)
- KiBot `auto_crop` post-processes the image to remove surrounding empty space. `enable_crop_workaround` exists for some ImageMagick versions, which shows that KiBot crops with ImageMagick. — [KiBot docs](https://kibot.readthedocs.io/en/latest/configuration/outputs/Render3DOptions.html)
- Published sizes: 2400 x 2400 rendered, then cropped to 1992 x 1573 ([jericho-adler](https://github.com/jericho-adler/volvo-polestar-passthrough-harness-box/pull/1)). 2000 x 2500 ([linalinn](https://github.com/linalinn/kicad-render)). 1080 x 1080 for video ([arturo182](https://gist.github.com/arturo182/57ab066e6a4a36ee22979063e4d5cce1)).

### Inferences (not sourced)
- Pillow: `img.getbbox()` on the alpha channel, then crop, add a fixed margin with `ImageOps.expand`, and `resize(..., Image.LANCZOS)` to halve the size. ImageMagick: `magick in.png -trim +repage -bordercolor none -border 6% -resize 50% out.png`. These were not run or checked against the docs here.
- Use PNG if transparency is kept. WebP supports alpha and is smaller, and GitHub renders it, but neither claim was checked here.

### Gaps
- No measured file sizes for PNG vs WebP vs JPEG renders were found.

## Lighting: avoiding washed-out or dark renders

### Takeaway
The kicad-cli light flags take intensities from 0 to 1. If a light flag is not given, the user's 3D viewer setting is used. Those defaults are low per light (0.2 for the camera light, about 0.25 for top and bottom, 0.168 for each of the 8 side lights at ±67°), and the total gives a balanced image. KiCad 10.0.0–10.0.3 had an over-bright top light in the real-time viewer, fixed in 10.0.4.

### Cited Findings
- 3D viewer ray-trace defaults: camera (0.2, 0.2, 0.2), top (0.247), bottom (0.247), and 8 side lights each 0.168 at elevations ±67° and azimuths 45/135/225/315°. Other defaults: shadows, reflections and refractions on, back floor off. — [KiCad source, eda_3d_viewer_settings.cpp](https://docs.kicad.org/doxygen/eda__3d__viewer__settings_8cpp_source.html)
- In the CLI job, `m_lightSideIntensity` defaults to (0.5, 0.5, 0.5) and `m_lightSideElevation` to 60. Top, bottom and camera have no initialiser. A light flag that is not given is "leave at default". — [job_pcb_render.h](https://docs.kicad.org/doxygen/job__pcb__render_8h_source.html); [command_pcb_render.cpp](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)
- `--light-side-elevation` default 60, range 0–90. — [KiCad source](https://docs.kicad.org/doxygen/command__pcb__render_8cpp_source.html)
- In KiCad 10 (Mar–Jun 2026), the real-time 3D top view was too bright, with traces barely visible. Tilting off-normal helped, and so did lowering the soldermask opacity. dsa-t reported the defaults restored in 10.0.4. — [KiCad forum](https://forum.kicad.info/t/v10-3d-viewer-top-view-too-bright/68046)
- Older bug: the ray-traced bottom view was much darker than the top, and the floor shadowed the bottom side. — [Launchpad bug 1838354](https://bugs.launchpad.net/bugs/1838354)
- One blogger found that KiCad's ray tracer gives little control over lights and floor, and moved to Blender for that reason. — [wyolum blog](https://wyolum.com/experimenting-pcb-rendering-using-kicad-freecad-and-blender/)

### Inferences
- The CLI side-light default (0.5) is about 3x the GUI per-light value (0.168). This is from code reading only and was not checked by rendering. If CLI renders look washed out, try `--light-side 0.2` to 0.3 and leave the others at their defaults.
- For a tilted isometric view, the camera light mainly fills the visible faces. A strong top light at -45° tilt flattens the solder mask. This is untested.

### Gaps
- No published example tunes `--light-*` values for a README render, so the light values above are code defaults, not proven good settings.
- It is not confirmed whether `--quality high` reads the GUI light settings or the job defaults. `--quality user` is documented to use the project's stored render settings ([KiCad 9 CLI docs](https://docs.kicad.org/9.0/en/cli/cli.html)).
