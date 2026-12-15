# Altium (AD26) via altium-mcp

## Tools (server: C:\Users\3adas\.altium-mcp-server\repo)
- Deferred: load with ToolSearch (`select:mcp__altium-mcp__run_altium_script,...`) first.
- `run_altium_script(script, timeout_seconds, force)`: body goes into `SandboxScript/Sandbox.pas` (procedure Run). Return text in `ResultText`; `SandboxLog('x')` lines appear in `steps`, the last one shows where it crashed. "never started" = compile error or stuck executor; "did not finish" = runtime crash after the last step (error dialog likely open).
- `get_screenshot(view_type='sch')`: low detail; use the EMF capture for readable images. `get_server_status`: reachability. Scripts are more reliable than the other tools.
- Never use `get_output_job_containers` (crashes). Altium must be open with BMS-Master.PrjPcb focused.
- Per change: read-only script, modifying script, save, compile, check nets (capture if the layout changed).

## Before every script
- If Altium is busy, a new script shows "another instance ... busy" and never runs.
- Server guard (local edit 2026-12-02, `server/altium_busy.py`, not upstream): refuses to launch if there is no X2.exe or more than one, a dialog is open, Altium doesn't answer within 2 s, or the last script didn't finish. Returns "Altium is busy" + reasons; `force=True` skips. Jobs run one at a time.
- Manual check: `C:\Users\3adas\.altium-mcp\venvs\11c58805fb71\Scripts\python.exe C:\Users\3adas\.altium-mcp-server\repo\server\altium_busy.py C:\Users\Public\altium_mcp`. If busy, tell the user what's open; don't retry in a loop.

## Reading PCB rules
- `get_pcb_rules` gives only descriptor + scopes (`pcb_utils.pas` GetPCBRules): no name, enabled, priority or clearance matrix.
- All rules: iterate `eRuleObject` (capped), print `RuleKind`, `Name`, `DRCEnabled`, `Priority`, `Scope1/2Expression`, `Descriptor` (`api/PCB_Interfaces.md` ~283-302).
- Clearance matrix: find the `eRule_Clearance` rule, destroy the iterator, print `GetState_DataSummaryString`, then `GetClearance(P1, P2)` on unregistered factory objects (track, SMD pad top hole 0, TH pad multilayer hole 1 mm, via, fill = "Copper", text, arc); destroy both after each pair. The Hole row can't be read this way: use a Design Rules screenshot and say so.
- Read 2026-12-02 (one clearance rule, pri 1, All/All, generic 0.25 mm). Track: track 0.127, SMD 0.127, TH 0.2, via 0.127, copper 0.25, text 0.15. SMD: SMD 0.15, TH 0.2, via 0.15, copper 0.25, text 0.15. TH: TH 0.2, via 0.2, copper 0.25, text 0.2. Via: via 0.127, copper 0.25, text 0.15. Copper: copper 0.25, text 0.2. Text: text 0.15. Hole (screenshot): 0.2 to via, 0.25 to the rest.
- Setting the matrix by script crashed (script-errors #31-32): use the Design Rules dialog.
- Modify a rule (worked 2026-12-02): find it, destroy the iterator, then `PreProcess`, `PCBM_BeginModify`, set (`MinLimit`/`MaxLimit` hole size, `Gap` hole-to-hole), `PCBM_EndModify`, `PostProcess`, read `Descriptor`.
- Create a rule (worked 2026-12-02): `PCBRuleFactory(eRule_...)`, set `Name`, `Scope1/2Expression`, value, `Comment`; `PreProcess`; `Board.AddPCBObject(R)`; `SendMessageToRobots(Board.I_ObjectAddress, c_Broadcast, PCBM_BoardRegisteration, R.I_ObjectAddress)`; `PostProcess`. Board outline clearance: `Gap` and `GetClearance(id, 10)` read 0.2 but `Descriptor` says "Gap=0mm": confirm in the dialog.
- `get_pcb_layer_stackup`: use `*_mils`; `*_um` is wrong (mils x 39.37).

## Setup and recovery
- `C:\Program Files\Altium\AD26\X2.EXE`. API docs: `C:\Users\3adas\.claude\skills\altium-script\references\` (`SCH_API_Reference.md`, `api\SCH_Interfaces.md`, `api\PCB_Interfaces.md`, `api\Constants.md`, `api\Other_Interfaces.md`). Examples: `C:\Users\3adas\.altium-mcp-server\repo\server\AltiumScript\*.pas`.
- Wedged executor: `"C:\Program Files\Altium\AD26\X2.EXE" -REditScript:Stop`, then ping (`ResultText := 'ping';`). Dialog open: ask the user to click OK; else ask for an Altium restart. "Connection closed": ping and resend.
- Never read `MasterEntryLocation`.

## Sandbox
- Only `S1..S3` (string), `I1..I3`, `B1` (integer), `Obj1..Obj5`, `List1` (nil: `List1 := TStringList.Create`), `ResultText`. No own vars or functions. `and`/`or` don't short-circuit: nest ifs.
- Numbers to text: `IntToStr`. Records: fixed-width strings + `StrToInt(Trim(Copy(S1, 1, 6)))`. `SandboxLog` before risky lines.
- `MilsToCoord(mil)`; 1 mil = 10000 units. Object ids: Note 2, Rectangle 4, Image 11, TextFrame 13, Wire 19, Label 22, NetLabel 24, Component 26, Parameter 27, ParameterSet 28, NoERC 35, Port 38, PowerObject 39, SheetEntry 40, SheetSymbol 41, HarnessConnector 53, HarnessEntry 54, SignalHarness 56.

## Schematic patterns
- Open: `Obj1 := SchServer.GetSchDocumentByPath(p)`; if nil `Client.OpenDocument('SCH', p)` and get again. Top level only: `SetState_IterationDepth(eIterateFirstLevel)`.
- Modify: `PreProcess(Obj1,'')`, per object `SendMessage(O.I_ObjectAddress, c_BroadCast, SCHM_BeginModify, c_NoEventData)` / `SCHM_EndModify`, `PostProcess`, `GraphicallyInvalidate`.
- Create: `SchObjectFactory(eX, eCreate_GlobalCopy)`, set fields, `Obj1.RegisterSchObjectInContainer(O)`, `SendMessage(Obj1.I_ObjectAddress, c_BroadCast, SCHM_PrimitiveRegistration, O.I_ObjectAddress)`.
  - Wire: `InsertVertex := 1; SetState_Vertex(1, P)` per vertex. GND: `Style 4`, `Orientation 3`, `Text 'GND'`.
  - Dashed box: eRectangle `Location`/`Corner`, `LineStyle eLineStyleDashed`, `IsSolid False`, `Transparent True`, colour `$808080`.
  - Text: eLabel, colour `$800000`; block titles FontID 5 (copy FontIDs from existing labels). Check bounding boxes for overlaps.
  - Diff-pair directive: eParameterSet on the wire + child eParameter `DifferentialPair=True` (`PSet.AddSchObject`). Nets end `_P`/`_N`.
- Delete: find one, destroy iterator, `Obj1.RemoveSchObject(O)` + registration message; loop with a max count, never `while <> nil`. In a SchLib, select + `RunProcess('Sch:Clear')` (script-errors #28).
- Move: `MoveByXY` (text follows), `RotateBy90(Location, eRotate90)`. Pin hot end = Location + PinLength along Orientation (0 R, 1 U, 2 L, 3 D).
- Save: `Client.OpenDocument('SCH', p).DoFileSave('')`. Compile: `RunProcess('WorkspaceManager:Compile')` (Action=Compile, ObjectKind=Project), then `DM_FocusedProject`: `DM_DocumentFlattened.DM_Nets/DM_Pins`, `DM_DifferentialPairCount`, `DM_ViolationCount/DM_Violations(i)` (`DM_ErrorKind`, `DM_LongDescriptorString`, `DM_RelatedObjects`). Skip `.Harness` docs in `DM_LogicalDocuments`.
- Harness type is on connector, port and Top sheet entry. After resizing a harness connector, set each entry's `DistanceFromTop` to another value and back.

## Part import (user's EasyEDA Loader, C:\dev\EasyEDALoader)
- `Client.ShowDocument(doc)`, then `ResetParameters; AddStringParameter('Parts','C123,C456'); AddStringParameter('Place','True'); AddStringParameter('X','13000'); AddStringParameter('Y','9500'); RunProcess('EasyEDA-Loader:EasyEDAImport');`. Result: `E:\Documents\AltiumEE\batch-import.txt`; library `E:\Documents\AltiumEE\EasyEDA.schlib/.pcblib`.
- Check LCSC stock/specs (exact MPN) first. Place in a free spot, read pins, capture to see joined pins, then move into place. New footprints may need an Altium restart.
- Fork: github abda-s/EasyEDALoader, branch `celestial-passives` (R/C drawn like the Celestial library: RKM values 4K7/100n, hidden pin numbers; other symbols on a 100 mil grid). Build: `dotnet build EasyEDA-Loader\EasyEDA-Loader.csproj -c Release`, `.\Package.ps1`, `.\Deploy.ps1` with Altium closed.
- A part already in EasyEDA.schlib reuses the cached symbol: delete it from the library first. Requests are cached (`%LOCALAPPDATA%\EasyEDA-Loader\cache`); keep them few, no proxy/IP rotation.

## Schematic images
- Select first-level objects except Note/TextFrame/Label/Image/Rectangle/type 42; `Client.ShowDocument(doc)`; `Client.SendMessage('Sch:Copy','',255,Client.CurrentView)`; `Sch:Deselect`; `powershell tools\emf2png.ps1 -Out <png> -Width 1800`; crop with PIL (`ImageOps.invert(im).getbbox()`, 20 px).

## Reading sheets without Altium
- `.SchDoc` is OLE: `olefile.OleFileIO(f).openstream('FileHeader')`, split on `|RECORD=`, text in `Text=`/`%UTF8%Text=`. No keyword grepping. Unsaved edits exist only in Altium.

## Via Shielding by script (worked 2026-12-15)
- `SU := PCBServer.PCBAdditionalObjectFactory.CreateSmartUnion(eViaShielding, nil)`, then on `SU.Options`: `Board`, `ViaNet`, `Net`, `AddObject(track)` per track, `MultipleObjects := True`, `Distance` (track edge to via edge), `Step` (gap between via edges, not pitch), `RowCount`, `RowStep`, `Stagger`, `AddCopper`, `AddPolyCutout`, and `TemplateVia` (Size, HoleSize, LowLayer, HighLayer, Net).
- PreProcess, `Board.AddPCBObject(SU)`, `SU.Rebuild`, PostProcess. Repour the GND planes. Members have `UnionIndex <> 0`.
- Include the angled tracks at the ends, or vias land too close to them. Check via-to-pad gaps after: it put vias 0.15 mm from U7 pads. With `AddCopper`, set `RemoveDead` on the polygon.
- Large or new edits: work on a copy outside the project, check it, confirm the real board is unchanged, then close it, replace the file and reopen. Keep a backup.

## Running the DRC
- `Board.RunBatchDesignRuleCheck('<path>.html', eDRC_HTML, False, False)` (constants `eDRC_HTML`, `eDRC_Text`, from ScriptingSystem.dll). Run it on a copy; about 2 s.
- Options are in the PcbDoc stream `Design Rule Checker Options6/Data`: `MAXVIOLATIONCOUNT=500` stops the check early, and `RULESETTOCHECK` (rule kinds, `api/Constants.md` `eRule_*`) leaves out 9, 11, 24, 51, 59 and 65 (creepage). On the copy, with the file closed, rewrite both with olefile `write_stream`, same total length.
- `SilkToSolderMaskClearance` is scoped to pads: check labels against vias separately.
