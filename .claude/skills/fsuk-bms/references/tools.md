# Tools

## LTspice (BMS-Master/sim/buck)
- `C:\Users\3adas\AppData\Local\Programs\ADI\LTspice\LTspice.exe -b file.cir` -> `.log` with `.meas`. Always use a timeout; `.save` only the needed nodes. TI TPS62933F model is patched (`TPS62933F_LTspice.lib`) and needs a rising VIN ramp. Charts: `sim/buck/charts/make_charts.py`; schematic SVG: `sim/buck/asc2svg.py`. A long run once stalled because the PC slept.

## STM32 (Firmware/BMS-Master)
- CubeMX 6.18.1 (`C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeMX`), skill `stm32cubemx`. The CLI can't set pins: edit the `.ioc`, check with `config load` + `config saveas`, then `project generate`. Only `USER CODE` blocks survive.
- CubeIDE headless build: `stm32cubeidec.exe --launcher.suppressErrors -nosplash -application org.eclipse.cdt.managedbuilder.core.headlessbuild -data <ws> -import <proj> -build BMS-Master/Debug`. It rewrites `.settings/language.settings.xml`: revert it. `Debug/` is ignored. Pinout: `Firmware/docs/make_pinout.py` -> `pinout.svg`. CubeMX login is the user's.

## PDF -> Markdown (tools/pdf2md.py)
- `python tools/pdf2md.py [file|folder] [--force] [--dry-run] [--cpu] [--no-ocr] [--max-mb N] [--postprocess]`. Docling on GPU (CUDA) with RapidOCR (torch). Output to `Reference Docs/MD Conversions/`; duplicate images removed; image-only PDFs rendered as pages; keeps Windows awake. 122 PDFs ~72 min.
- GPU needs `torch 2.14.1+cu126` + `torchvision 0.29.1+cu126` (GTX 1650 4 GB, driver 621). `pip install -U docling` may install CPU torch: check `torch.cuda.is_available()`.
- Docling limits: merged cells spill into the next row; superscripts in cells read as text. Paths over 260 chars: `\\?\` prefix with `\` separators.
- Image-only PDFs (e.g. printed web pages): render with pymupdf (`page.get_pixmap(dpi=110)`) and read the images. Say if text is cut off.

## OCR book project (E:\Documents\Books\the ocr shit)
- Scanned Erickson & Maksimovic -> searchable PDF. `tools/pipeline.py`: MinerU (GPU) parse, 1852 equations extracted, render/score, mathcheck, optional voters (PP-FormulaNet, UniMERNet, LaTeX-OCR in `.venv-voters` torch cu118; GLM-OCR via llama.cpp Vulkan), Gemini tiebreak, review sheets, FINAL.pdf. Result: 1690 accepted, 117 review, 13 kept as scan. Report: `reports/Scanned equation OCR accuracy.md` (GTX 1650 has no bf16).

## Git and docs
- LF->CRLF warnings are harmless. Check `git status` and untracked files before committing; build output and run logs (`tools/pdf2md*.log/out`) are ignored. Scratch files in `tools/` (`_*.py`, `_*.csv`): don't commit without asking.
- Root README explains the project; BMS-Master README sections end with Sources. Block diagrams are SVG (from Excalidraw, no .excalidraw file). The schematic PDF is exported by the user.
