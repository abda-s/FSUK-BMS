# KiCad 10 ray-traced render settings (kicad-cli pcb render + 3D viewer)

Sources:
- KiCad source on GitLab, read from the `10.0` branch. Exceptions: `job_pcb_render.cpp` and one handler excerpt (section 5) were read on `master` only.
- docs.kicad.org 10.0 and forum threads.
- Local checks on this PC (2026-12-15): `kicad-cli version` prints `10.0.6`; `kicad-cli pcb render --help` output; `%APPDATA%\kicad\10.0\3d_viewer.json` exists and was read.

Short URL names used below:
- CMD = https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp
- JOBH = https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h
- JOBC = https://gitlab.com/kicad/code/kicad/-/raw/master/common/jobs/job_pcb_render.cpp
- HANDLER = https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp (`JobExportRender`)
- VSET = https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp
- ADAPT = https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp
- SCENE = https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp
- CLR = https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/settings/color_settings.cpp
- CLIDOC = https://docs.kicad.org/10.0/en/cli/cli.html

## 1. kicad-cli pcb render flags, and what each quality level turns on

### Takeaway
`--quality high` turns on anti-aliasing, floor, post-processing, procedural textures, reflections, shadows, refractions and plated/bare copper differentiation. `basic` (the default) turns off reflections and procedural textures, and ties floor, shadows and post-processing to `--floor`. `user` applies none of these overrides and uses the 3D viewer's saved settings. Every run sets all the lights from the `--light-*` flags, even with `user`.

### Cited Findings
Flags (help text and defaults from CMD; enum strings from JOBC):
- `--output/-o`: must end `.png`, `.jpg` or `.jpeg`. Anything else gives "Invalid image format" — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp). JPEG is saved with `wxIMAGE_OPTION_QUALITY` 90 — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- `--width/-w` default 1600, `--height/-h` default 900 — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- `--side`: `top` (default), `bottom`, `left`, `right`, `front`, `back` — [JOBC](https://gitlab.com/kicad/code/kicad/-/raw/master/common/jobs/job_pcb_render.cpp), [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- `--background`: `default`, `transparent`, `opaque`. The help says the default is transparent for PNG and opaque for JPEG. A transparent background sets both background layers to `COLOR4D(1,1,1,0)` — [JOBC](https://gitlab.com/kicad/code/kicad/-/raw/master/common/jobs/job_pcb_render.cpp), [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- `--quality`: the installed 10.0.6 help reads "Options: basic, high, user, job_settings", default `"basic"` (measured: local `kicad-cli pcb render --help`). The `master` serializer read lists only basic, high and user — [JOBC](https://gitlab.com/kicad/code/kicad/-/raw/master/common/jobs/job_pcb_render.cpp) — so the two disagree. Trust the installed binary. The C++ enum has `BASIC, HIGH, USER, JOB_SETTINGS` — [JOBH](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h)
- Installed 10.0.6 `--preset` help: "Options: follow_pcb_editor, follow_plot_settings, or user-defined preset name", default `"follow_plot_settings"` (measured: local `--help`)
- An invalid `--quality` or `--side` value is not reported as an error, because the `getToEnum` result is ignored — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- `--preset`: help reads "Options: %s, %s, or user-defined preset name", default `FOLLOW_PLOT_SETTINGS`. Passing the legacy flag gives "Invalid preset" — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp). The docs name the strings `follow_pcb_editor` and `follow_plot_settings` (default) — [CLIDOC](https://docs.kicad.org/10.0/en/cli/cli.html)
- `--use-board-stackup-colors`: "Use colors defined in the board stackup instead of those in the preset". The job default `m_useBoardStackupColors` is `true`, but the CLI sets it from the flag — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp), [JOBH](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h)
- `--floor`: "Enables floor, shadows and post-processing, even if disabled in quality setting" — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp). In the code it only feeds the `basic` and job-settings branches; `high` forces the floor on anyway — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- `--perspective`: perspective projection instead of ortho (default ortho) — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp), [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- `--zoom`: double, default 1.0. Applied with `camera.Zoom_T1` — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp), [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp). The docs call it an integer, but the source parses a double — [CLIDOC](https://docs.kicad.org/10.0/en/cli/cli.html)
- `--pan 'X,Y,Z'`: the docs give millimetres — [CLIDOC](https://docs.kicad.org/10.0/en/cli/cli.html). `--pivot 'X,Y,Z'` is "relative to the board center in centimeters". `--rotate 'X,Y,Z'` takes degrees; the help example is `'-45,0,45'` for isometric — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- Camera order on the first frame: side view command, then pivot, pan, zoom, then `RotateX/Y/Z_T1(DEG2RAD(...))` — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- `--light-top/--light-bottom/--light-side/--light-camera`: `'R,G,B'` or a single number, range 0-1. An empty flag leaves the job default — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp). Job defaults: `m_lightSideIntensity = VECTOR3D(0.5,0.5,0.5)`, while top, bottom and camera have no explicit initializer — [JOBH](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h). `VECTOR3` is `VECTOR3() = default;` with `T x{}; T y{}; T z{};`, so those three start at (0,0,0) — [vector3.h](https://gitlab.com/kicad/code/kicad/-/raw/10.0/libs/kimath/include/math/vector3.h)
- `--light-side-elevation`: integer, 0-90, default 60 — [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- How the lights are set: `raytrace_lightColorTop/Bottom/Camera` come from the three intensities. All 8 `raytrace_lightColor` entries get the side intensity. Elevation is `+elev` for the first 4 lights and `-elev` for the last 4. Azimuth is fixed at `45,135,225,315,45,135,225,315` — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- A light whose colour is below 1/255 is skipped — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)

Quality branches in `JobExportRender` (verbatim field names) — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp):
- BASIC: `raytrace_anti_aliasing = true`; `raytrace_backfloor`, `raytrace_post_processing` and `raytrace_shadows` all `= m_floor`; `raytrace_procedural_textures = false`; `raytrace_reflections = false`; `differentiate_plated_copper = true`; `raytrace_refractions = true`; `raytrace_recursivelevel_refractions = 1`
- HIGH: `raytrace_anti_aliasing`, `raytrace_backfloor`, `raytrace_post_processing`, `raytrace_procedural_textures`, `raytrace_reflections`, `raytrace_shadows`, `raytrace_refractions` and `differentiate_plated_copper` all `= true`. Sample counts and recursion levels are not changed, so they come from the user's `3d_viewer.json`.
- JOB_SETTINGS: copies the job's `m_antiAlias` (default true), `m_floor` (false), `m_postProcess` (false) and `m_proceduralTextures` (false) — [JOBH](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h)
- USER: there is no branch for it. `cfg` starts as a copy of the user's settings (`cfg.m_Render = userCfg->m_Render;`, plus `m_Camera` and `m_LayerPresets`, from `GetAppSettings<EDA_3D_VIEWER_SETTINGS>("3d_viewer")`). The light assignments above still overwrite the user's light colours afterwards.
- If `--preset` is empty, the code forces every `show_footprints_*` flag to true. A preset name that is not found is silently ignored, with no error.

- The settings key for post-processing is `render.raytrace_post_processing` — [VSET](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp)

### Inferences
- From the source read: top, bottom and camera lights are 0 (off) on every CLI run unless you pass `--light-top`, `--light-bottom` or `--light-camera`. That includes `--quality user`. Side lights default to 0.5 at 60° elevation. Not tested by rendering. For the viewer's own balance, pass its defaults: `--light-top 0.247 --light-bottom 0.247 --light-camera 0.2 --light-side 0.168 --light-side-elevation 67`.
- Unverified: the "post-processing" toggle is believed to be an SSAO pass. No source was read for this.
- For the best CLI output: `--quality high --perspective --floor` (floor is redundant with high) and `--background opaque` for JPEG. To raise sample counts, edit `3d_viewer.json` (section 2), because `high` keeps the user's counts.
- The docs say `user` "uses the render settings stored in the project". The source reads the app-level `3d_viewer` settings, not the project — [CLIDOC](https://docs.kicad.org/10.0/en/cli/cli.html) vs [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp). I trust the source.

### Gaps
- The exact 10.0.6 tag was not diffed against the `10.0` branch. The installed help shows `job_settings`, which the `master` serializer read did not list.
- What `--quality job_settings` does from the CLI was not checked. The CLI has no flags for the job's `anti_alias`, `post_process` or `procedural_textures`, so they probably stay at the job defaults (true, false, false) (inference).
- Render time per quality level was not measured.
- Whether SSAO is the post-processing step was not confirmed in this source pass.

## 2. --quality user: config file and JSON keys

### Takeaway
The settings are the app settings named `3d_viewer`, so the file is `%APPDATA%\kicad\10.0\3d_viewer.json` on Windows. That was confirmed on this PC, where `meta.version` is 4. All the ray-trace keys are under `render.`.

### Cited Findings
- The local file `%APPDATA%\kicad\10.0\3d_viewer.json` exists (measured). It stores colours as strings, e.g. `"raytrace_lightColorTop": "rgb(63, 63, 63)"` and `raytrace_lightColor` as a list of `"rgb(43, 43, 43)"`. These are the 0.247 and 0.168 defaults × 255. Local values match the defaults below. Also `use_stackup_colors` is `false` on this PC, and `render.plated_and_bare_copper` is `false`.
All keys and defaults below are from [VSET](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp).

Feature toggles:
- `render.engine`: OPENGL
- `render.raytrace_anti_aliasing`: true
- `render.raytrace_backfloor`: false (this is the floor)
- `render.raytrace_post_processing`: true
- `render.raytrace_procedural_textures`: true
- `render.raytrace_reflections`: true
- `render.raytrace_refractions`: true
- `render.raytrace_shadows`: true

Sample counts:
- `render.raytrace_nrsamples_shadows`: 3
- `render.raytrace_nrsamples_reflections`: 3
- `render.raytrace_nrsamples_refractions`: 4

Recursion levels:
- `render.raytrace_recursivelevel_reflections`: 3
- `render.raytrace_recursivelevel_refractions`: 2

Spread:
- `render.raytrace_spread_shadows`: 0.05
- `render.raytrace_spread_reflections`: 0.025
- `render.raytrace_spread_refractions`: 0.025

Lights:
- `render.raytrace_lightColorCamera`: (0.2,0.2,0.2,1)
- `render.raytrace_lightColorTop`: (0.247,0.247,0.247,1)
- `render.raytrace_lightColorBottom`: (0.247,0.247,0.247,1)
- `render.raytrace_lightColor`: a list of 8 entries, each (0.168,0.168,0.168,1)
- `render.raytrace_lightElevation`: `[67,67,67,67,-67,-67,-67,-67]`
- `render.raytrace_lightAzimuth`: `[45,135,225,315,45,135,225,315]`

Copper and silk:
- `render.plated_and_bare_copper` (member `differentiate_plated_copper`): false
- `render.use_board_editor_copper_colors`: false
- `render.subtract_mask_from_silk`: false
- `render.clip_silk_on_via_annulus`: false
- `render.opengl_copper_thickness`: false

Visibility:
- `render.show_board_body`, `render.show_plated_barrels`, `render.show_zones`: true
- `render.show_soldermask_top/bottom`, `render.show_silkscreen_top/bottom`, `render.show_solderpaste`: true
- `render.show_copper_top` and `render.show_copper_bottom` are wired to each other's member fields, so the key names are swapped against the members.

Colours and presets:
- `use_stackup_colors`: true
- `layer_presets`: list of user presets, each with `colors` and `layers`
- `current_layer_preset`

Floor material: `bgTop * 0.125`, casts no shadow, reflection recursion 1. The floor and ceiling are quads that use the top background colour — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)

### Inferences
- Close KiCad before editing `3d_viewer.json`, or it may overwrite the file on exit. This is general KiCad behaviour and was not tested here.
- Raising `raytrace_nrsamples_*` reduces noise in shadows and reflections, at the cost of render time. No timing source was found.

### Gaps
- The GUI label for each key in the 10.0 docs was not read. The 3D viewer section of the pcbnew manual is past the part fetched.

## 3. Board colours: presets, stackup colours, theme keys, olive mask over copper

### Takeaway
The colour order is: preset colours (or the colour theme), then board stackup colours if enabled, then overrides. With the default 0.83 mask alpha, about 17% of the copper behind the mask shows through. With `differentiate_plated_copper` on (forced by `basic` and `high`), unplated copper is drawn in a fixed orange/brown. Green at 83% plus brown/orange at 17% reads as olive. Fixes: raise the mask alpha toward 1.0 with a `#RRGGBBAA` stackup colour or theme `rgba()`, hide zones, or use a darker or bluer green.

### Cited Findings
- Colour order in `GetLayerColors`: the current preset's colours, else the default theme; then stackup colours if enabled; then `m_ColorOverrides` — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)
- Visibility per preset: `FOLLOW_PCB` uses the board's layer visibility (board body always on); `FOLLOW_PLOT_SETTINGS` uses the plot layer selection; any other found preset uses `preset->layers` — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)
- In the CLI, a preset named "legacy colors" forces `m_UseStackupColors = false` — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- Colour theme keys for the 3D viewer: `3d_viewer.background_bottom`, `3d_viewer.background_top`, `3d_viewer.board`, `3d_viewer.copper`, `3d_viewer.silkscreen_bottom`, `3d_viewer.silkscreen_top`, `3d_viewer.soldermask_bottom`, `3d_viewer.soldermask_top`, `3d_viewer.solderpaste` and `3d_viewer.user_1..45` — [CLR](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/settings/color_settings.cpp)
- Theme files live in `config/kicad/10.0/colors/user.json`. The format is e.g. `"soldermask_top": "rgba(20, 51, 36, 0.831)"`, and the last value is opacity — [forum](https://forum.kicad.info/t/v10-3d-viewer-top-view-too-bright/68046)
- Default 3D colours: mask `(0.08,0.20,0.14,0.83)`; silk `(0.94,0.94,0.94,1)`; copper/finish `(0.75,0.61,0.23,1)`; board `(0.43,0.45,0.30,0.90)`; paste `(0.5,0.5,0.5,1)`; background top `(0.80,0.80,0.90)`, bottom `(0.40,0.40,0.50)` — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)
- Named stackup colours (RGB 0-255), all from [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp):
  - Mask (all alpha 0.83): Green 20,51,36; Light Green 91,168,12; Saturated Green 13,104,11; Red 181,19,21; Light Red 210,40,14; Red/Orange 239,53,41; Blue 2,59,162; Light Blue 1 54,79,116; Light Blue 2 61,85,130; Green/Blue 21,70,80; Black 11,11,11; White 245,245,245; Purple 32,2,53; Light Purple 119,31,91; Yellow 194,195,0
  - Silk (alpha 1): White 245,245,245; Green; Red; Blue; Black 11,11,11; Purple; Yellow
  - Finish: Copper 184,115,50; Gold 178,156,0; Silver 213,213,213; Tin 160,160,160
  - Board: FR4 natural 109,116,75 (0.83); FR4 natural, dark 51,43,22 (0.83); PTFE; Polyimide; Phenolic; Brown 1-3; Aluminum
- A stackup colour name starting with `#` is parsed with `KIGFX::COLOR4D(aColorName)` (a hex string). Any other name is looked up in the lists above; an unknown name gives an empty `COLOR4D()` — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)
- How `COLOR4D(wxString)` parses hex: it tries `SetFromHexString` first. `#RRGGBBAA` keeps alpha (`a = (tmp & 0xFF) / 255.0`); `#RRGGBB` gives alpha 1.0; `#RGB` is rejected. Anything else goes to `wxColour::Set`. `ToHexString` always writes `#RRGGBBAA` — [color4d.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/gal/color4d.cpp)
- No setting named "render copper under mask" appeared in the full `render.*` key list read. The nearest are `render.plated_and_bare_copper` and `render.show_zones` — [VSET](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp). The CLI `basic` and `high` levels force `differentiate_plated_copper = true`, so only `--quality user` (or `job_settings`, which leaves it alone) can turn it off — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)
- Mask transparency in the ray tracer: `TransparencyControl(solderMask_gray, 1.0f - m_SolderMaskColorTop.a)`. Shininess goes from `0.85*128` up to 512 as the mask gets darker; reflection is `clamp(gray*0.3, 0.02, 0.16)`; the mask uses 1 refraction ray — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)
- Copper materials: plated copper diffuse is `ConvertSRGBToLinear(m_CopperColor * 0.3f)`; non-plated copper diffuse is fixed at `(0.191, 0.073, 0.022)`. With `differentiate_plated_copper` on, copper layers use the fixed orange `(184,115,50)/255` and the non-plated material, and plated pads are drawn separately with the finish colour — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)
- Copper layers are not clipped by the mask. The mask is a slab with the openings subtracted — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)
- Lowering mask alpha to 0.431 in `user.json` made traces more visible in the V10 realtime viewer. A reply says "Done in KiCad 10.0.4", but the thread does not show what was changed — [forum](https://forum.kicad.info/t/v10-3d-viewer-top-view-too-bright/68046). The tracking issue #23211 was not read.
- Older advice: darken the mask colour rather than turning the lights down — [forum](https://forum.kicad.info/t/raytracing-lighting-setting-on-kicad-5-99/28191)

### Inferences
- Olive tint: the mask lets `1 - 0.83 = 17%` of the copper behind it through. The bare-copper orange/brown mixed with mask green gives olive over pours, while bare FR4 areas look darker green. This is reasoning from the code above, not a stated cause in any source.
- Ways to avoid it, untested by rendering:
  - (a) Set the stackup mask colour to a custom hex. A 6-digit `#RRGGBB` already gives alpha 1.0 (fully opaque). `#RRGGBBF2` gives about 0.95. The parser is confirmed, but not tested end-to-end through the stackup file reader. Use this with `--use-board-stackup-colors`. It is the only fix here that also keeps the HASL tin colour on pads (section 4).
  - (b) Use the theme `3d_viewer.soldermask_top` with `rgba(...,0.95-1.0)` and do not pass `--use-board-stackup-colors`, or the stackup colour wins. Without stackup colours, the finish-to-colour mapping (HASL → tin) does not apply, so pads show the theme copper colour.
  - (c) Hide zones (`render.show_zones` false, with `--quality user`). This loses the pour outline.
  - (d) Pick a darker, cooler green such as "Green/Blue" 21,70,80 or "Saturated Green".
- Raising alpha makes traces under the mask almost invisible. Real green mask shows traces mostly through relief (thickness), and KiCad models that only weakly.

### Gaps
- Not checked: whether the `.kicad_pcb` stackup reader keeps an 8-digit `color` string intact before `COLOR4D(hex)` sees it.
- The local `colors` theme folder showed no files (measured), so the theme `user.json` shape was not seen locally.
- `builtin_color_themes.h` defaults for the `3d_viewer.*` theme keys were not read.
- No source explains the olive effect directly.

## 4. Untented vias, HASL finish, plated holes

### Takeaway
The finish string sets the exposed copper colour: HASL/HAL gives Tin grey, ENIG gives Gold. Plated barrels are drawn with the plated-copper material when `show_plated_barrels` is on. How tented vias are handled was not found in the scene code read.

### Cited Findings
- Finish to colour, only when stackup colours are on: OSP gives Copper; names ending "IG" or "gold" give Gold; names starting HAL/HASL or ending tin/nickel give Tin; names ending silver give Silver. Bottom copper is set equal to top — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)
- The docs say the copper finish "also sets the color of exposed copper in the 3D viewer" — [pcbnew docs](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)
- Via and pad barrels are a `RING_2D` with `m_Copper`, drawn only if `show_plated_barrels` is on. Holes are cut from the board body. The mask subtracts THT holes — [SCENE](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)
- The "plated vs bare copper" feature was added in MR 405 — [GitLab MR 405](https://gitlab.com/kicad/code/kicad/-/merge_requests/405) (not read in detail)
- `use_board_editor_copper_colors` makes the 3D view use the PCB editor layer colours — [ADAPT](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)

### Inferences
- With HASL plus stackup colours, pads and untented via annuli render as tin grey (160,160,160) when `differentiate_plated_copper` is on. Copper under the mask stays the fixed orange. Untented vias should show the plated material, because mask openings come from the board's mask layers (via tenting adds or removes the mask opening). Not tested.

### Gaps
- Not found in the scene code: how tenting settings (board-level or per-via in KiCad 9/10) feed the 3D mask openings.

## 5. Known issues, Windows, render time

### Takeaway
No GitLab issue was found specifically about kicad-cli render timeouts on Windows. Known points:
- There is no timeout in the render loop.
- A missing preset, or a bad quality or side value, fails silently.
- The realtime (OpenGL) viewer was reported too bright in 10.0.0.
- Model loading speed on Windows was not researched with opened sources.

### Cited Findings
- The render loop is `for( bool first = true; raytrace.Redraw( false ); first = false )`, with no timeout. Models come through `PROJECT_PCB::Get3DCacheManager` — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/master/pcbnew/pcbnew_jobs_handler.cpp)
- Silent failures: unknown `--preset` name, and invalid `--quality` or `--side` — [HANDLER](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp), [CMD](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)
- Feature request for missing render options (silk clipping, hide zones, hide layers, filter components) against 9.0.0 — [GitLab #20126](https://gitlab.com/kicad/code/kicad/-/work_items/20126)
- V10 realtime 3D top view too bright; mask opacity workaround; fixed in 10.0.4 per a forum reply — [forum](https://forum.kicad.info/t/v10-3d-viewer-top-view-too-bright/68046)

### Inferences
- On Windows, give kicad-cli render a generous timeout (minutes) when using `high` at large sizes. Cost grows with pixel count and with sample counts × recursion levels. No measured numbers.

### Gaps
- No measured render times per quality level.
- No found issue about embedded (in-board) models failing in kicad-cli on Windows.
- No GitLab issue search was done for 10.0.x render regressions.
