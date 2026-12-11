# ICOCR & ICDB

**ICOCR** reads chip markings from a microscope camera or a saved image, matches them against the local component catalogue and displays the part information and pinout. **ICDB** is the catalogue editor for component records, chip-marking aliases, package variants and pin descriptions.

The **0.9.1** Windows release includes both apps. They use the same local database and pinout renderer. OCR runs on your PC.

## Download and install

Open [GitHub Releases](https://github.com/SpaceMonkey9000/ICOCR/releases) and get ICDB and one ICOCR edition.

| Windows x64 installer | What it provides |
| --- | --- |
| `ICDB_0.9.1_Setup.exe` | Catalogue editor and the initial component database |
| `ICOCR_0.9.1_CPU_Setup.exe` | Camera and OCR app for CPU recognition |
| `ICOCR_0.9.1_GPU_Setup.exe` | Camera and OCR app with CUDA acceleration for compatible NVIDIA GPUs |

1. Close both apps before installing or upgrading.
2. Run the ICDB installer and one ICOCR installer. Both install per user and include the runtime. ICOCR CPU and GPU use the same install location, so installing one edition replaces the other.
3. Start ICOCR, select your camera and scan a chip. For an existing catalogue, check that both apps point to the same DATA folder in **Settings → Data and documentation**.

The default shared folder is `%LOCALAPPDATA%\ICSuite\DATA`. ICDB installs `db\components.sqlite` when the selected DATA folder has no database. ICOCR installs the recognition models and seeds the factory rules. Reinstalling preserves the existing database and rule files.

## ICOCR

![ICOCR identifying an SN65HVD231 on a board and showing its SOIC-8 pinout](images/ICOCR_3.jpg)

- Select a camera or choose **Open image**. Drag a box around a chip and press **Scan** or **Enter**. Clicking a detected chip outline selects and scans it immediately.
- Click a result under **Recognised markings** to inspect the match. Double-click to confirm the result and add it to **History**. History keeps the package selection for each entry during the session.
- Use **Search ICDB by part or marking** to look up a device directly. Choose the matching package above the pinout. **Info** shows stored function information, and **Pin info** shows available descriptions for the selected device and package. Scroll to zoom the pinout or drag to pan.
- Use **Freeze** to hold the current frame, **Focus peaking** to check focus, and **Capture** to save a full-resolution frame. The marking and chip outlines track board movement in the live preview.
- Open a matched device with **Open in ICDB**, stage a new device with **Add to ICDB**, or attach a top marking with **Add alias**. After saving in ICDB, use **Settings → Tools → Reload database** in ICOCR.

### Recognition and diagnostics

The fast scan path and live OCR sleep reduce unnecessary processing. Live OCR can resume when the scene changes, when you select a new region or when you start a manual scan.

Matching uses the component catalogue and saved chip-marking aliases. Some aliases are restricted by package. If a short marking has several candidates, compare the package and check the manufacturer’s datasheet. **Search datasheet** opens a search for the active part or marking.

Enable **Diagnostics** in **Settings → View** to inspect OCR lines, candidate matches and rules applied. **Save diagnostics ZIP** exports the original frame, the annotated frame and a text report.

## ICDB

![ICDB showing the BTS70012-1ESP component record, function information and pinout](images/ICDB_1.jpg)

- **Components** searches and edits device records, function information and source references, including available datasheet excerpts, truth tables and electrical data. Use **Aliases** to manage chip markings and their package restrictions.
- **Pinout library** edits package layouts, pin numbers, names and assignments. A device can have multiple package variants, with pin descriptions specific to that device and variant.
- **Import** previews catalogue and pinout changes. ICDB supports part-number CSV and structured JSON import, and can export catalogue data as JSON.
- **View changes** lists staged edits. **Save** commits them to the shared SQLite database and keeps a rolling `components.sqlite.bak` beside it.

Both apps draw pinout diagrams directly from the saved definitions. After an ICDB save and a database reload in ICOCR, the latest saved pinout is available at the bench.

## Screenshots

| ICOCR | ICDB |
| --- | --- |
| [74HC86 pin descriptions](images/ICOCR_2.jpg) | [Pinout library and device assignments](images/ICDB_2.jpg) |
| [Multiple detected chips](images/ICOCR_3.jpg) | [74HC14 pin descriptions](images/ICDB_3.jpg) |
| [Microcontroller package pinout](images/ICOCR_4.jpg) | [Import view](images/ICDB_4.jpg) |
| [DS1307 identification](images/ICOCR_5.jpg) | |

## Report an issue

Include the app version and steps to reproduce the problem. For an ICOCR recognition issue, include the expected and actual readings and a diagnostics ZIP when available. For ICDB, include the database version shown in the status bar. [Open a GitHub issue](https://github.com/SpaceMonkey9000/ICOCR/issues).
