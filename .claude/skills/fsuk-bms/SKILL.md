---
name: fsuk-bms
description: How to work on the FSUK-BMS repo (Formula Student accumulator BMS, Altium + STM32). Use for any schematic/PCB/Altium change, part import, datasheet check, LTspice sim, firmware/CubeMX work, README update or commit in this project.
---

# FSUK-BMS

## Rules
- Short, plain, factual; no larping. Chat and every file. Keep all info. Re-read and cut before sending/saving.
- Every number has a source (datasheet section/table/figure, rule number, URL, file) or a stated measurement. Say what wasn't checked; label inferences. Read `references/mistakes.md` before reviews, audits or numbers.
- Read the datasheet before acting or answering.
- Commit/push only when asked. Never put the SDC TDR file in the repo. Never type credentials. No proxy/IP rotation for EasyEDA.
- Altium: place/import parts; wire only when asked. The user edits at the same time: re-read positions right before each change.
- When the user says stop, stop and wait. Report anything that failed or was worked around.
- Easy mechanical work (doc edits, file sorting, lookups) can go to haiku/sonnet subagents; design decisions and Altium scripting stay in the main session.

## Repo (E:\Documents\Racing\FSUK-BMS, GitHub abda-s/FSUK-BMS, main)
- `BMS-Master/`: Altium project (`BMS-Master.PrjPcb`, `Sheets/*.SchDoc`, `BMS-Master-PCB.PcbDoc`), `README.md` (write-up; Progress/to-do at the end), `docs/`, `sim/buck/` (LTspice), `BMS-Master_Schematics.pdf` (user exports via `BMS-Master.OutJob`).
- `BMS-Module/`: second Altium project. `Firmware/BMS-Master/`: CubeMX/CubeIDE (STM32G474RBT6, 128 KB flash); `Firmware/README.md` pin table.
- `Reference Docs/` (Shared/Master/Module). Markdown copies in `Reference Docs/MD Conversions/<same path>/`: read those first.
- `tools/pdf2md.py` (PDF to Markdown, GPU), `tools/emf2png.ps1` (schematic capture).

## References
- `references/mistakes.md`: every correction the user made.
- `references/altium.md`: MCP tools, busy check, reading PCB rules, script patterns, part import, images.
- `references/script-errors.md`: every script failure. Read before a script; append after a new one.
- `references/design.md`: design facts, pins, parts, open items.
- `references/tools.md`: LTspice, CubeMX/CubeIDE, pdf2md, OCR project, git.

## Workflow
1. Altium script: busy check, read `script-errors.md` and the API docs for anything new, read-only script first, then modify, save, compile, quote the resulting nets. PCB rules: use altium.md "Reading PCB rules", not `get_pcb_rules`.
2. Bulk moves/renames: dump pin->net, change, dump again, `diff` (must match).
3. Schematic change shown in the README: recapture the image (no notes), update the text with sources, update Progress. Check to-dos against the sheets before ticking.
4. Datasheets: the `.md` in `MD Conversions`; render the page (pymupdf) for merged-cell tables and figures.
5. Commit when asked: `git status`, nothing sensitive or build output, one clear message with the Co-Authored-By line, push.
