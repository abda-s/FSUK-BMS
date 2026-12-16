# Rendering KiCad PCBs in Blender (vs kicad-cli pcb render)

Target: KiCad 10.0.6, Blender 5.2, Windows. Research date 2026-12-15. Nothing below was tested on this machine; all of it is from the linked pages.

## 1. Current options and version compatibility

### Takeaway
pcb2blender is still the main KiCad-to-Blender route, but its last release (v2.17.5) targets KiCad 9 and Blender 5.1. KiCad 10 + Blender 5.2 support exists only in an unmerged PR (#140) or via manual workarounds. The fallback with no plugin is `kicad-cli pcb export glb` and Blender's glTF importer. KiLeidoscope is a new KiCad 10 IPC-API bridge (Sept 2026), young and not yet assessed.

### Cited Findings
- pcb2blender README badges: Blender 4.5 LTS and 5.1, KiCad 9.0. No mention of KiCad 10. — [pcb2blender README](https://github.com/30350n/pcb2blender)
- Workflow: KiCad exporter plugin writes a `.pcb3d` file ("Export to Blender (.pcb3d)" in pcbnew); Blender importer reads it via File > Import > PCB (.pcb3d). Exporter installs via KiCad Plugin and Content Manager or by unzipping into the plugin dir as `pcb2blender_exporter`; importer via Blender Get Extensions ("PCB 3D Importer") or Install from Disk. — [pcb2blender README](https://github.com/30350n/pcb2blender)
- Releases: v2.17.5 (21 Apr, adds Blender 5.1), v2.17.4 (adds Blender 5.0), v2.17.3 (Blender 4.5 LTS). Release tag for 2.17.5 is `v2.17.5-k9.0-b5.1`. — [releases](https://github.com/30350n/pcb2blender/releases); [issue #132](https://github.com/30350n/pcb2blender/issues/132)
- Blender 5.2: importer v2.17.5 does not install on Blender 5.2.0 LTS (issue opened 7 Aug 2026). Reported workaround: set `blender_version_max` to `5.2.1` in `blender_manifest.toml`; user says .pcb3d files then import correctly. — [issue #138](https://github.com/30350n/pcb2blender/issues/138)
- KiCad 10: plugin manager "Install" button greyed out in KiCad 10. Workarounds reported: copy release zip into plugins folder renamed `pcb2blender_exporter`, or Plugin and Content Manager "Install from File..." with the release zip (worked on KiCad 10.0.3; failed for one macOS user). — [issue #132](https://github.com/30350n/pcb2blender/issues/132)
- Maintainer (26 Jul 2026): KiCad 10 "migrated all 3D models to STEP files", so the VRML material names that pcb2blender used to drive component colours/surfaces are gone; matching by colour is the only option and is "obviously very inconsistent". Another user: you currently need KiCad 9 WRL models for good renders of KiCad 10 designs. — [issue #132](https://github.com/30350n/pcb2blender/issues/132)
- KiCad 10 ships STEP-only 3D model libraries. — [KiCad 10.0.0 release post](https://www.kicad.org/blog/2026/03/Version-10.0.0-Released/index.html)
- PR #140 "Support KiCad 10 and Blender 5.2 LTS" (opened 6 Oct 2026, still open): updates plugin metadata for KiCad 10, adds oblong drill shape, raises `blender_version_max` (now 5.4.0), adds Matte Black mask, raises Pillow pixel limit. Author reports 25 importer tests passing on Blender 5.2.2; one user reports working with KiCad 10.0.8 + Blender 5.2.3. A reviewer found round drills exported as oval (fixed in a later commit that was not re-tested in Blender). Author says he is no longer maintaining the PR. — [PR #140](https://github.com/30350n/pcb2blender/pull/140)
- Issue #142 (12 Nov 2026) asks the maintainer for a new release with KiCad 10/Blender 5.2 support; no reply. — [issue #142](https://github.com/30350n/pcb2blender/issues/142)
- Other open pcb2blender issues include: "New version no longer respecting solder mask color" (#108), "Crash on Import" (#114), "Improve solder joint meshes" (#111), "CLI" (#23), inner layers not in .pcb3d (#21). — [issues list](https://github.com/30350n/pcb2blender/issues)
- KiLeidoscope: KiCad 10 plugin using the IPC API, live two-way KiCad-Blender link, renders in Cycles, mirrors a `kicad-cli pcb export glb` command internally. Releases 0.3.5-0.3.7 in late Sept 2026; macOS experimental. Author says pcb2blender needs "several manual steps" and is one-way; both "can do the job" for a finished board. A search snippet says it works only with KiCad 10 and Blender 5.1 or 5.2 (not seen on the fetched page). — [KiCad forum thread](https://forum.kicad.info/t/kileidoscope-open-source-real-time-interactive-kicad-to-blender-bridge-flex-pcb-ims-pcb-support/71755); repo https://github.com/nvrooijen/KiLeidoscope
- KiCad 10 `kicad-cli pcb export glb` / `step` flags (same set; STEP adds `--no-optimize-step`): `--no-unspecified`, `--no-dnp`, `--variant`, `--grid-origin`, `--drill-origin`, `--subst-models` (replace VRML with STEP/IGS of the same name), `--board-only`, `--cut-vias-in-body`, `--no-board-body`, `--no-components`, `--component-filter`, `--include-tracks` (time consuming), `--include-pads` (time consuming), `--include-zones` (time consuming), `--include-inner-copper`, `--include-silkscreen` ("as a set of flat faces"), `--include-soldermask` ("as a set of flat faces"), `--fuse-shapes`, `--fill-all-vias`, `--no-extra-pad-thickness`, `--min-distance` (default 0.01mm), `--net-filter`, `--user-origin`. — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)
- `kicad-cli pcb export vrml` has a smaller set: `--no-unspecified`, `--no-dnp`, `--variant`, `--user-origin`, `--units` (mm, m, in default, tenths), `--models-dir`, `--models-relative`. — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)
- `kicad-cli pcb render` flags for comparison: `-w/-h` (default 1600x900), `--side`, `--background`, `--quality`, `--preset`, `--use-board-stackup-colors`, `--floor`, `--perspective`, `--zoom`, `--pan`, `--pivot`, `--rotate`, `--light-top/-bottom/-side/-camera`, `--light-side-elevation`. — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)
- A KiCad CLI docker issue showed a GLB export with all `--include-*` flags plus `--subst-models`; the docker build once dropped colours that the GUI export kept. — [kicad-cli-docker issue #8](https://gitlab.com/kicad/packaging/kicad-cli-docker/-/issues/8) (via search snippet, not fetched)
- Blender's glTF importer/exporter uses Metal/Rough PBR materials. — [Blender manual glTF 2.0 page](https://docs.blender.org/manual/fi/5.0/addons/import_export/scene_gltf2.html) (via search snippet; docs.blender.org returned 403 to fetch)
- KiBot has a `blender_export` output that drives Blender + pcb2blender; it "needs very big dependencies" and is "complex to setup". — [KiBot blender_export](https://kibot.readthedocs.io/en/latest/configuration/outputs/blender_export.html)
- Paid alternative: CircuitKit (Superhive) KiCad/Gerber importer add-on. — [Superhive listing](https://superhivemarket.com/products/circuitkit-pcb-to-3d) (not reviewed)

### Inferences
- For KiCad 10.0.6 + Blender 5.2 today, pcb2blender needs either PR #140's branch or the two hand fixes (install-from-file in KiCad, bump `blender_version_max`). Neither is a supported release. Expect component materials to be poor because KiCad 10 models are STEP.
- The GLB route uses only supported, documented tools, but materials arrive as basic PBR colours; board look must be rebuilt in Blender by hand or script.

### Gaps
- Not checked whether PR #140 has merged since 25 Nov 2026.
- Not checked whether KiCad 10 GLB export carries the board stackup solder mask colour.
- KiLeidoscope's Blender version range, material handling and headless use were not documented in the fetched thread.

## 2. Realistic materials

### Takeaway
pcb2blender ships its own PCB shader node setup, derived from PCB-Arts' stylized-blender-setup, which uses black/white layer masks to choose where copper, mask and silkscreen show. No source gave concrete numeric shader values for mask/ENIG/FR4 edge beyond rough guidance.

### Cited Findings
- pcb2blender "PCB Shader node setup ... is inspired by the stylized-blender-setup repository by PCB-Arts" (https://github.com/PCB-Arts/stylized-blender-setup). — [pcb2blender README](https://raw.githubusercontent.com/30350n/pcb2blender/master/README.md)
- pcb2blender assigns textures automatically and adds tin to the pads; no manual node setup needed. — [Gawron, hackaday.io, 11 Nov 2024](https://hackaday.io/project/181031-hardware-data-logger/log/234385-turning-kicad-designs-into-realistic-renders-with-pcb2blender-and-blender)
- PCB-Arts tutorial: the shader uses black-and-white masks exported from CAD to decide where copper, solder mask or silkscreen are visible (texture approach, not geometry). — [Wevolver Part 1](https://www.wevolver.com/article/rendering-pcbs-part-1-preparation-textures-and-uv-unwrapping) (via search snippet)
- PCB-Arts Part 3 (17 May 2022): Bevel node into Normal for IC/SMD edges; IC label texture with Extension "Extended"; IC body roughness mapped 0.4-0.8; noise displacement for close-ups. — [Wevolver Part 3](https://www.wevolver.com/article/rendering-pcbs-part-3-final-steps)
- Older hackaday.io log: make the mask a lighter shade of the same colour used for top copper; gold pads with higher metallic and lower roughness. — [hackaday.io Remoticon log](https://hackaday.io/project/175077-remoticon-kicad-to-blender-pcb-renders/log/185976-getting-from-kicad-render-to-blender) (via search snippet)
- free2ki plugin was suggested to apply materials to 3D models. — [Hackaday, 3 Jan 2024](https://hackaday.com/2024/01/03/from-kicad-to-blender-for-a-stunning-render)
- A commercial procedural PCB add-on recommends Cycles for refractive solder masks. — search snippet for [Procedural PCB Generator](https://superhivemarket.com/products/procedural-pcb-generator)
- KiCad GLB `--include-silkscreen` / `--include-soldermask` export these as flat faces (real geometry, not textures). — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)

### Inferences
- Texture/mask approach (pcb2blender) is lighter and gives a translucent-mask look via shader; GLB geometry approach gives separate mesh objects you must assign materials to.

### Gaps
- No source with numeric subsurface/transmission values for mask, HASL vs ENIG copper, or FR4 edge.
- pcb2blender's own node internals not documented on its README; would need to inspect the add-on or stylized-blender-setup repo.

## 3. Lighting, camera, render settings

### Takeaway
Sources agree on Cycles with denoising. Little else is written down: lighting and camera are placed by hand in every write-up found.

### Cited Findings
- Cycles, max samples 1000, denoise on; light placed by trial and error, enlarge light radius for softer shadows; "Camera to View" for framing. Dated 8 Jul 2025, versions not given. — [HardLabs blog](https://poleblog.pages.dev/blog/render_blender_pcb)
- Cycles; enable Denoising Data and AO passes, denoise in compositor. — [Wevolver Part 3](https://www.wevolver.com/article/rendering-pcbs-part-3-final-steps)
- Gawron added lights, background and camera by hand in "one evening"; low sample count left visible noise. — [hackaday.io](https://hackaday.io/project/181031-hardware-data-logger/log/234385-turning-kicad-designs-into-realistic-renders-with-pcb2blender-and-blender)
- KiBot Blender export auto-creates a camera and one default light if none given (`camera`, `light`, `add_default_light`, `auto_camera_z_axis_factor` 1.1, `point_of_view` default top). — [KiBot Blender_ExportOptions](https://kibot.readthedocs.io/en/latest/configuration/outputs/Blender_ExportOptions.html)

### Gaps
- No sourced PCB-specific HDRI setup, focal length, depth of field or shadow catcher settings. Blender manual pages for these returned 403.
- No sourced render times on a normal PC.

## 4. Problems: Altium-import models, missing models, scale, performance

### Takeaway
Main known problem for KiCad 10 is component materials (STEP models carry no named materials pcb2blender can map). Other points are unverified.

### Cited Findings
- STEP-only models in KiCad 10 break pcb2blender material mapping. — [issue #132](https://github.com/30350n/pcb2blender/issues/132)
- GLB export of tracks, pads and zones is flagged "time consuming" by KiCad. — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)
- PR #140 raised Pillow `MAX_IMAGE_PIXELS` to 300 million, suggesting large boards hit the image limit for layer textures. — [PR #140](https://github.com/30350n/pcb2blender/pull/140)
- Reported issues: crash on import (#114), mask colour ignored (#108), shader performance (#24). — [issues list](https://github.com/30350n/pcb2blender/issues)
- VRML export defaults to inches (`--units` default `in`), so scale must be set on export or import. — [KiCad 10 CLI docs](https://docs.kicad.org/10.0/en/cli/cli.html)

### Gaps
- Nothing found on how Altium-imported footprints with embedded STEP models behave in pcb2blender or GLB export.
- No data on model-count limits or Blender memory use for large boards.

## 5. Headless scripting

### Takeaway
Yes. Blender runs headless with `blender -b [file.blend] -P script.py -- args`. KiBot already wraps pcb2blender headless. pcb2blender itself has no CLI exporter (open issue #23); `kicad-cli pcb export glb` is fully scriptable.

### Cited Findings
- `-b/--background` runs with no UI; `-P/--python` runs a script; arguments after `--` are passed to the script via `sys.argv`; arguments run in order, so set output before rendering; `--python-exit-code` sets exit code on Python errors; `-o`, `-F`, `-x`, `-f`, `-a` for render output. Example `blender -b animation.blend -o //render_ -F PNG -x 1 -a`. — [Blender manual, command line arguments](https://docs.blender.org/manual/en/4.5/advanced/command_line/arguments.html) (via search snippet; fetch returned 403)
- KiBot `blender_export` runs Blender + pcb2blender from KiBot config, with outputs, camera, lights and points of view. — [KiBot](https://kibot.readthedocs.io/en/latest/configuration/outputs/Blender_ExportOptions.html)
- pcb2blender issue "CLI" (#23, Jun 2023) still open. — [issues list](https://github.com/30350n/pcb2blender/issues)

### Inferences
- Repeatable README renders: `kicad-cli pcb export glb ...` then `blender -b scene.blend -P render.py -- board.glb out.png`, with a saved scene holding lights, camera and materials. This is a plan, not tested.
- When it is worth it: Blender is worth the setup only for a few hero/product shots where mask translucency, solder, bevels and studio lighting matter. For routine README images on every revision, `kicad-cli pcb render` is one command with no extra tools; Blender adds a fragile plugin chain (on KiCad 10 + Blender 5.2) and hand-tuned materials.
