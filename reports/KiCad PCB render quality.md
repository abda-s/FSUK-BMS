# Render the BMS board with kicad-cli first

For README images of this board, use `kicad-cli pcb render` with these settings:
- `--quality high --perspective`
- all four light flags passed explicitly
- board stackup colours
- a large square canvas, followed by a crop, pad and downscale step

Blender is worth it only for one or two product shots. The pcb2blender plugin has no release for KiCad 10.0.6 + Blender 5.2. The plugin-free GLB route works, but every material and light has to be built by hand.

Three things matter most:
- The CLI overwrites the lights on every run, so the top, bottom and camera lights are off unless you pass them.
- `high` forces the floor, shadows, reflections and plated/bare copper on, but takes its sample counts from `%APPDATA%\kicad\10.0\3d_viewer.json`.
- The default mask is only 83% opaque. This is the likely cause of an olive tint over copper pours. A custom `#RRGGBBAA` mask colour in the stackup fixes it.

Nothing here was rendered or timed on this PC. The facts come from the KiCad 10 source, the docs and published examples. The values I chose in the recipe are marked as untested.

## The CLI overwrites lights; quality levels set fixed feature sets

`--quality` accepts `basic` (default), `high`, `user` and `job_settings` on the installed 10.0.6 (measured with local `--help`).

- `basic` turns off reflections and procedural textures. Floor, shadows and post-processing follow `--floor`.
- `high` sets **anti-aliasing, floor, post-processing, procedural textures, reflections, shadows, refractions and `differentiate_plated_copper` all true**. It leaves sample counts and recursion levels as they are in `3d_viewer.json` ([pcbnew_jobs_handler.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)).
- `user` has no branch of its own. Every level starts from a copy of the app-level `3d_viewer` render settings, and `user` just applies no overrides. The docs say it uses project settings, but the source reads the app-level settings ([CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html) vs [handler](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)).

`--preset` decides layer visibility and colours. It accepts `follow_pcb_editor`, `follow_plot_settings` (default) or a user preset name.
- With `follow_plot_settings`, visibility follows the board's plot layer selection. With `follow_pcb_editor`, it follows the editor's layer visibility ([board_adapter.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)). Check the plot layer selection on the Altium-imported board, or pass `--preset follow_pcb_editor`.
- An unknown preset name is silently ignored.
- A preset named "legacy colors" forces stackup colours off ([handler](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)).
- A bad `--quality` or `--side` value is also not reported ([command_pcb_render.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)).

Because these failures are silent, check that the image changes when you change a flag.

### Lights

On every run, including `user`, the handler sets the lights from the CLI job, not from `3d_viewer.json` ([handler](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)):
- Top, bottom and camera light colours come from the job's values.
- All 8 side lights get the `--light-side` value, at ±`--light-side-elevation` and fixed azimuths of 45/135/225/315°.

The job defaults are **side 0.5 at 60°**, and top, bottom and camera start at zero ([job_pcb_render.h](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/jobs/job_pcb_render.h), [vector3.h](https://gitlab.com/kicad/code/kicad/-/raw/10.0/libs/kimath/include/math/vector3.h)). Lights below 1/255 are skipped ([create_scene.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)). So pass all four light flags.

The 3D viewer's own defaults are **camera 0.2, top 0.247, bottom 0.247, side 0.168 at 67°** ([eda_3d_viewer_settings.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp)). These are a reference point only: I found no published, tuned values for README renders.

### Other flags

- `-w/-h` default to 1600×900.
- `--zoom` takes a decimal number (default 1.0).
- `--rotate 'X,Y,Z'` is in degrees. The help text's isometric example is `-45,0,45`.
- `--pan` is in mm. `--pivot` is in cm from the board centre.
- `--perspective` replaces the default orthographic view.
- `--background` accepts `default`, `transparent` or `opaque`.
- `--use-board-stackup-colors` is off unless you pass it ([command_pcb_render.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/kicad/cli/command_pcb_render.cpp)).
- JPEG is saved at quality 90 ([handler](https://gitlab.com/kicad/code/kicad/-/raw/10.0/pcbnew/pcbnew_jobs_handler.cpp)). Use PNG.

A leading minus in `--rotate` can be read as a new option. A KiCad developer's workaround is `--rotate "'-45,0,45'"` or `--rotate \'-45,0,45\'`, depending on the shell ([forum](https://forum.kicad.info/t/automatic-generation-of-images-of-the-3d-model/56163)).

The render loop has no timeout ([handler, master](https://gitlab.com/kicad/code/kicad/-/raw/master/pcbnew/pcbnew_jobs_handler.cpp)). I found no published render times.

## 3d_viewer.json holds the sample counts that `high` keeps

The file is `%APPDATA%\kicad\10.0\3d_viewer.json`. It exists on this PC with `meta.version` 4. Colours are stored as strings such as `"rgb(63, 63, 63)"`.

Defaults ([eda_3d_viewer_settings.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_viewer/eda_3d_viewer_settings.cpp)):

| Key | Default | Note |
|---|---|---|
| `render.raytrace_nrsamples_shadows` / `_reflections` / `_refractions` | 3 / 3 / 4 | Kept by `high`. Raising them should reduce noise (inference; time cost not measured) |
| `render.raytrace_recursivelevel_reflections` / `_refractions` | 3 / 2 | Kept by `high` |
| `render.raytrace_spread_shadows` / `_reflections` / `_refractions` | 0.05 / 0.025 / 0.025 | Shadow and reflection softness |
| `render.raytrace_backfloor` | false | The floor. `basic` and `high` override it |
| `render.raytrace_post_processing`, `_anti_aliasing`, `_shadows`, `_reflections`, `_refractions`, `_procedural_textures` | true | |
| `render.plated_and_bare_copper` | false | `basic` and `high` force it true. Only `user` keeps the file value |
| `render.show_zones`, `show_plated_barrels`, `show_soldermask_*`, `show_silkscreen_*` | true | |
| `render.subtract_mask_from_silk`, `clip_silk_on_via_annulus` | false | |
| `render.raytrace_lightColor*`, `raytrace_lightElevation`, `raytrace_lightAzimuth` | see above | Overwritten by the CLI on every run |
| `use_stackup_colors` (top level, not under `render.`) | true (false on this PC) | |

Close KiCad before editing the file, or it may overwrite your changes on exit. This is general behaviour and was not tested here.

The floor is a flat quad coloured `bgTop × 0.125` that casts no shadow ([create_scene.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp)).

## An 83% opaque mask is the likely source of olive pours

Colours are applied in this order: preset or theme, then board stackup colours (if enabled), then overrides ([board_adapter.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)).

How the default mask behaves in the ray tracer ([create_scene.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_rendering/raytracing/create_scene.cpp) unless noted):
- The named stackup "Green" mask is **RGB 20,51,36 at alpha 0.83**. Every named mask colour uses 0.83 ([board_adapter.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp)).
- Mask transparency is `1 − alpha`.
- Copper under the mask is not clipped.
- With `differentiate_plated_copper` on (forced by `high`), copper under the mask is a fixed orange-brown, and exposed plated copper takes the finish colour.

My interpretation, not stated in any source: 17% orange showing through 83% green gives olive over the pours, while bare FR4 areas show a different green.

### The fix

Set the top and bottom solder mask colours in the board stackup to a custom hex value. I did not check the KiCad 10 menu path.
- A name starting with `#` is parsed as hex. `#RRGGBB` gives alpha 1.0, and `#RRGGBBAA` keeps the alpha you give ([board_adapter.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp), [color4d.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/common/gal/color4d.cpp)).
- Not checked: whether the `.kicad_pcb` reader passes an 8-digit hex string through intact.

Use it with `--use-board-stackup-colors`, because that also maps the finish:
- A finish name starting with **HAL or HASL gives Tin (160,160,160)** on pads and untented via rings ([board_adapter.cpp](https://gitlab.com/kicad/code/kicad/-/raw/10.0/3d-viewer/3d_canvas/board_adapter.cpp), [pcbnew docs](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html)).
- Named silk "White" is 245,245,245.
- The alternative, setting `3d_viewer.soldermask_top` to `rgba(…, 0.95)` in a colour theme, loses the HASL mapping.

Caveats:
- With an opaque mask, traces under it almost disappear, because KiCad models the mask's relief only weakly (inference).
- The Altium import may not carry stackup colours or finish names, so check the stackup first.
- I did not find how via tenting feeds the 3D mask openings.

## Framing: render big and square, then crop and pad

kicad-cli's auto-framing leaves empty space. Hackaday commenters found "about half the image" empty ([Hackaday](https://hackaday.com/2024/05/04/giving-your-kicad-pcb-repository-pretty-pictures)).

What others do:
- The most polished published example renders **2400×2400 with `--quality high --perspective --rotate '-45,0,45' --zoom 0.62`**, then crops to the board and pads back to about 7–8% margins ([jericho-adler PR #1](https://github.com/jericho-adler/volvo-polestar-passthrough-harness-box/pull/1)).
- KiBot does the same crop with an ImageMagick trim (`auto_crop`) ([KiBot docs](https://kibot.readthedocs.io/en/latest/configuration/outputs/Render3DOptions.html)).
- `--side front` is an edge-on view, so don't use it for this ([kicad-tools #3702](https://github.com/rjwalters/kicad-tools/issues/3702)).
- Rendering at 2× and downscaling is general supersampling practice ([Unigine](https://developer.unigine.com/docs/latest/principles/render/antialiasing/supersampling)), not PCB-specific advice.

My inference for this 2.1:1 board: a 45° yaw makes the outline nearly square, while a 20–30° yaw keeps it wide, which suits a README column. Try both.

### Background

A transparent PNG is the common choice, but transparent areas show dark on GitHub dark mode. The fix is a `<picture>` element with `prefers-color-scheme` ([GitHub blog](https://github.blog/developer-skills/github/how-to-make-your-images-in-markdown-on-github-adjust-for-dark-mode-and-light-mode/)). The GitHub mobile apps always report light mode ([DEV](https://dev.to/srbhr/how-to-display-different-images-for-github-light-mode-and-dark-mode-edg)).

`high` forces the floor on. If the floor quad shows in the frame, `-trim` crops to the floor instead of the board. I did not check whether it shows, or how its shadow looks on a transparent background.

## Blender pays off only for a few product shots

**pcb2blender** has no working release for this setup:
- Its latest release, v2.17.5, targets **KiCad 9 and Blender 5.1** ([README](https://github.com/30350n/pcb2blender)).
- It does not install on Blender 5.2 unless you edit `blender_version_max` ([#138](https://github.com/30350n/pcb2blender/issues/138)).
- On KiCad 10 it has to be installed from file ([#132](https://github.com/30350n/pcb2blender/issues/132)).
- KiCad 10 and Blender 5.2 support exists only in PR #140, which is unmerged and no longer maintained by its author ([PR #140](https://github.com/30350n/pcb2blender/pull/140)).
- KiCad 10 ships only STEP models ([release post](https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/index.html)). The maintainer calls its component material mapping "very inconsistent" ([#132](https://github.com/30350n/pcb2blender/issues/132)).

**The plugin-free route:**
- Export with `kicad-cli pcb export glb --include-tracks --include-pads --include-zones --include-silkscreen --include-soldermask`, then import into Blender's glTF importer ([CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)).
- You then rebuild the materials, lights and camera by hand. Published write-ups use Cycles with denoising ([HardLabs](https://poleblog.pages.dev/blog/render_blender_pcb), [Wevolver](https://www.wevolver.com/article/rendering-pcbs-part-3-final-steps)).
- It can be scripted: `blender -b scene.blend -P render.py -- board.glb out.png`.
- Not checked: whether the GLB keeps the stackup mask colour, and how the Altium-imported embedded models export.

**KiLeidoscope**, a KiCad 10 IPC bridge, is too new to assess ([forum](https://forum.kicad.info/t/kileidoscope-open-source-real-time-interactive-kicad-to-blender-bridge-flex-pcb-ims-pcb-support/71755)).

My conclusion: kicad-cli covers README images. Most bad results come from three defaults: lights reset on every run, the 83% mask, and loose auto-framing. Leave Blender until pcb2blender has a KiCad 10 / Blender 5.2 release and a product shot is needed.

## Recommended recipe for this board

1. **Stackup colours.** In the board stackup, set the top and bottom solder mask colours to a custom hex. Start with `#14402CF2`: a slightly brighter green than the default 20,51,36, at alpha about 0.95 (my pick, untested). Set the finish to a HASL entry, check the silk is White, and save. Leave `3d_viewer.json` sample counts at their defaults. Raise them only if shadows look grainy.

2. **Render.** This is PowerShell. `master.kicad_pcb` stands for the converted board file. The `"'...'"` quoting is untested in PowerShell; if it fails, try `\'-45,0,45\'`.

```powershell
kicad-cli pcb render master.kicad_pcb -o render_raw.png -w 3200 -h 3200 `
  --quality high --perspective --use-board-stackup-colors --background transparent `
  --preset follow_pcb_editor --rotate "'-45,0,45'" --zoom 0.62 `
  --light-top 0.247 --light-bottom 0.247 --light-camera 0.2 `
  --light-side 0.168 --light-side-elevation 67
```

   A second view with a yaw of 25 (`"'-45,0,25'"`) keeps the board wide. For flat top and bottom views, use `--side top` (or `bottom`) with no `--rotate` and no `--perspective`.

3. **Check the first render** for:
   - the light balance
   - mask colour and opacity (this shows whether the 8-digit hex survived)
   - whether the floor is visible
   - render time

   If the floor shows, close KiCad and set these in `3d_viewer.json`:
   - `render.raytrace_backfloor` false
   - `render.plated_and_bare_copper` true

   Then render with `--quality user` in place of `high`. The other `high` features already default to true in that file.

4. **Crop, pad and halve.** ImageMagick; this command was not run here.

```powershell
magick render_raw.png -trim +repage -bordercolor none -border 7% -resize 50% docs/img/master_iso.png
```

5. **GitHub.** Wrap the image in a `<picture>` element, with an opaque-background version for dark mode.
