# 🔭 AstroLogbook — Deep-Sky Session Logbook & Multi-Rig Planner

**AstroLogbook** is a fast, **100% local desktop application** built for astrophotographers to index massive FITS archives, track multi-session / multi-rig integration time, curate a deep-sky & exoplanet portfolio, and plan upcoming imaging nights with real sky framing and direct **N.I.N.A.** export.

> **🔒 Privacy-First & 100% Local:** Your database (`astro_logbook.db`), FITS metadata, equipment profiles, and session logs **never leave your computer**. There are no accounts, no cloud sync, and no telemetry. The application works completely offline—optional internet requests are only initiated when you choose to download public astronomical catalogs (OpenNGC/SIMBAD), fetch DSS2 sky survey cutouts, or query weather/geolocation APIs.

---

## 📖 Table of Contents

1. [Why AstroLogbook? (The Problem It Solves)](#-why-astrologbook-the-problem-it-solves)
2. [Key Capabilities at a Glance](#-key-capabilities-at-a-glance)
3. [Download & Quick Start (Windows Executable)](#-download--quick-start-windows-executable)
4. [Step-by-Step User Manual](#-step-by-step-user-manual)
   * [Step 1: Observatory & Scanner Configuration](#step-1-observatory--scanner-configuration)
   * [Step 2: Setting Up Optics, Cameras, Filters & Rigs](#step-2-setting-up-optics-cameras-filters--rigs)
   * [Step 3: Indexing Your FITS Archive](#step-3-indexing-your-fits-archive)
   * [Step 4: Portfolio Curation & Session Micro-Management](#step-4-portfolio-curation--session-micro-management)
   * [Step 5: Smart Multi-Rig Night Planning & Framing](#step-5-smart-multi-rig-night-planning--framing)
5. [Running from Source (For Developers)](#-running-from-source-for-developers)
6. [Project Architecture & Database Schema](#-project-architecture--database-schema)
7. [Roadmap & Planned Improvements](#-roadmap--planned-improvements)

---

## 🌌 Why AstroLogbook? (The Problem It Solves)

After a few months or years of deep-sky imaging, every astrophotographer runs into the same organizational wall:

* **"What have I actually imaged so far?"** Sub-frames are scattered across years, folders, and external drives. Knowing your true total integration time per target—or how many hours of `Ha` vs. `OIII` vs. `SII` you have on a multi-year mosaic—requires digging through folders manually.
* **"Where are the raw files stored?"** Between active acquisition drives, NAS backups, and cold-storage external HDDs, finding the exact `lights` folder for a session from two winters ago takes minutes of searching.
* **"Which target fits which rig tonight?"** If you own more than one telescope/camera combination (e.g., a wide-field refractor for large emission nebulae and a long-focal-length RC for galaxies or exoplanet transits), deciding what to shoot based on Moon phase, altitude window, and sensor Field of View (FOV) is a nightly puzzle.

**AstroLogbook** solves this entire workflow in a single standalone desktop app: **Download → Configure → Index → Curate → Plan → Export**.

---

## ✨ Key Capabilities at a Glance

* **Zero-Pixel-Overhead FITS Scanner:** Reads only the 2880-byte ASCII FITS header blocks up to `END` without loading heavy 16-bit image arrays into RAM. Indexes tens of thousands of sub-frames in seconds.
* **Siril / N.I.N.A. Folder Intelligence:** Recursively scans `lights` folders (`light`, `lights`, `lights_ha`, etc.) while automatically skipping calibration folders, temporary processing directories (`process`, `calibrated`, `masters`), and post-processed derivatives (`starless`, `drizzle`, `stacked`).
* **Astronomical Night Grouping:** Shifts timestamps back by 12 hours (`DATE-OBS - 12h`) so sub-frames captured before and after midnight are cleanly grouped into a single astronomical night.
* **Calibration Set Detection:** Automatically inspects sibling directories next to `lights` (`darks`, `flats`, `biases`, `darkflats`) to record a calibration bitmask (`D`, `F`, `B`, `DF`) without opening calibration files.
* **Direct Disk Location & Explorer Launch:** Stores the exact `folder_path` for every imported session—hovering any session displays its path, and clicking the **Folder icon** opens the directory directly in Windows Explorer.
* **Multi-Channel Filter Breakdown:** Visualizes per-filter integration bars and wavelength-accurate badges (`Ha`, `OIII`, `SII`, `L-Enhance`, `L-Extreme`, `L-Ultimate`, `LRGB`, `No Filter`).
* **Smart Multi-Rig Planner & DSS2 Framing Assistant:** Evaluates thousands of OpenNGC/SIMBAD objects against your active rigs, Moon separation, and local weather forecast, complete with interactive camera rotation over real **DSS2 sky survey** cutouts and 1-click export to **N.I.N.A. sequences (`.json`)** or **Calendar (`.ics`)**.

---

## 🚀 Download & Quick Start (Windows Executable)

No Python installation, command line, or technical setup is required.

1. Go to the **[Releases](../../releases)** page on GitHub and download the latest Windows archive (e.g., `AstroLogbook-vX.X-win64.zip` or `AstroLogbook.exe`).
2. Extract the archive to a permanent folder on your PC (for example, `C:\Astro\AstroLogbook\`).
   > ⚠️ **Important:** Keep `AstroLogbook.exe` in a dedicated writable folder (not inside `Program Files` or a temporary ZIP preview), because the app stores your local database (`astro_logbook.db`) and settings (`config.json`) right next to the executable.
3. Double-click **`AstroLogbook.exe`** to launch the application.

On first launch, AstroLogbook automatically creates next to the `.exe`:
* `astro_logbook.db` — your private local SQLite database (pre-seeded with standard astronomical filters).
* `config.json` — your observatory coordinates and scanner filter rules.

*(Upgrading later is as simple as replacing `AstroLogbook.exe` with the newer release while keeping your existing `astro_logbook.db` and `config.json` files.)*

---

## 📘 Step-by-Step User Manual

### Overview of the Cockpit

The interface is organized into a **persistent Left Sidebar** (displaying tonight's Lunar Ephemeris, Night Weather, and Astronomical Darkness window) and **three main workspace tabs**:

1. **Session Logbook** (Portfolio & Acquisition Sessions)
2. **Equipment & Rigs** (Optics, Cameras, Filters & Rig Profiles)
3. **Target Planner** (Multi-Rig Recommendations, DSS2 Framing & Exports)

#### Theme Support — Default Dark Cockpit
<img width="1908" height="995" alt="Default Dark Cockpit Theme" src="https://github.com/user-attachments/assets/46717b68-906d-4b42-b6ca-20c75ae8775c" />

#### Theme Support — Red Night Vision Mode
Click **Night Vision** in the top-right bar during field sessions to switch the entire interface to deep red-adapted contrast:
<img width="1911" height="997" alt="Red Night Vision Theme" src="https://github.com/user-attachments/assets/10aad23c-32dd-4980-a71c-6f503e2ecbcd" />

---

### Step 1: Observatory & Scanner Configuration

Before scanning your drives or running the night planner, click **`Settings...`** in the top-right toolbar:

1. **Observatory Coordinates (`Default Latitude` / `Default Longitude`):** Enter your imaging site coordinates in decimal degrees (or use **`Detect Location...`** inside the Target Planner tab for automatic detection).
2. **Minimum Altitude (`Min Altitude °`):** Targets below this elevation are excluded from night planning windows (default: `25°`).
3. **Minimum Session Integration (`Min Session Integration (min)`):** Filters out short test/focus sequences during FITS scanning (e.g., setting `10` ignores any sequence totaling less than 10 minutes).
4. **Exclude Folder Keywords:** Comma-separated substrings (e.g., `dark, flat, bias, calib, master, reject, bad, trash, test`) used to skip non-science or test files during directory traversal.

*(Optional — One-Time Catalog Download)* **Get the Offline Deep-Sky Catalog:**
Switch to the **Target Planner** tab and click **`Download Local CSV`** once. This downloads the public **OpenNGC** catalog (`openngc.csv`) to your local folder so both **Target Enrichment** and **Night Planning** work completely offline thereafter.

---

### Step 2: Setting Up Optics, Cameras, Filters & Rigs

Open the **`Equipment & Rigs`** tab to define your imaging gear. Defining your rigs *before* scanning allows AstroLogbook to automatically match FITS headers (`INSTRUME` and `TELESCOP`) to the right setup.

<img width="1902" height="984" alt="Equipment and Rig Management" src="https://github.com/user-attachments/assets/768f0bf9-1796-43b6-a0d8-59a818811372" />

1. **Optics / Telescopes:** Add each telescope or lens with its native **Focal Length (mm)**, **Aperture (mm)**, and **Reducer/Barlow Factor** (e.g., `0.8` for a 0.8x reducer, `1.0` for native). Effective focal length is calculated automatically.
2. **Cameras (OSC / Mono):** Enter **Sensor Width (px)**, **Height (px)**, **Pixel Size (µm)**, and check **`Mono (LRGB/SHO)`** for monochrome sensors (or leave unchecked for One-Shot Color sensors).
3. **Filters:** Standard filters (`No Filter`, `UV/IR Cut`, `L`, `R`, `G`, `B`, `Ha`, `OIII`, `SII`, `L-Enhance`, `L-Extreme`, `L-Ultimate`) are pre-loaded; add any custom filters with their band type (`Broadband`, `Dual-Band`, `Narrowband`).
4. **Configured Optical Rigs:** Combine an **Optic + Camera + Default Filter** into a named Rig profile. AstroLogbook immediately computes and displays:
   * **Effective Focal Length (`mm`)**
   * **Image Scale (`"/px`)**
   * **Sensor Field of View (`arcmin × arcmin`)**

> 💡 **Tip:** Double-click any Optic, Camera, Filter, or Rig row (or click the **Pencil** icon) to edit its parameters at any time.

---

### Step 3: Indexing Your FITS Archive

Click **`+ Scan FITS Folder`** in the top navigation bar and select any root directory (an individual target folder, a single night, a whole year, or your entire astrophotography archive drive).

#### How the Scanner Works Locally on Your Disk:
1. **Siril/Standard Structure Traversal:** Recursively walks subdirectories looking inside folders matching `light`, `lights`, `lights_ha`, etc., while skipping `process`, `calibrated`, `masters`, `reject`, and `_quarantine` folders.
2. **Header-Only Extraction:** Reads `OBJECT`, `DATE-OBS`, `EXPTIME`, `FILTER`, `INSTRUME`, `TELESCOP`, `GAIN`, `CCD-TEMP`, `ROTATANG`/`POSANGLE`, and `RA`/`DEC` directly from the FITS header.
3. **Fallback Target Naming:** If `OBJECT` is missing or generic (`UNKNOWN`, `TEST`), the scanner automatically infers the target name from the parent folder hierarchy.
4. **Automatic Classification:** Identifies catalog objects (`M`, `NGC`, `IC`, `Sh2`), recognizes exoplanet transit hosts (`TOI-`, `WASP-`, `HAT-P-`, `Kepler-`, etc.) with the **`Exo`** badge, and detects sibling calibration sets (`D F B DF`).
5. **Incremental Speed:** Every imported frame is indexed locally in `scanned_files` by `(file_path, file_size, mtime)`. Re-scanning a 20,000-file drive skips already-indexed files in milliseconds and imports only new sessions.

---

### Step 4: Portfolio Curation & Session Micro-Management

Once imported, switch to the **`Session Logbook`** tab to explore and fine-tune your archive.

<img width="1451" height="882" alt="Portfolio and Session Management" src="https://github.com/user-attachments/assets/a32ff1d0-7671-4cc6-91ec-fd460df618b9" />

#### Portfolio List (Left Pane)
* **Search & Filter:** Filter targets instantly by catalog ID, friendly name, or 3-letter object type acronym (`Nbl`, `Glx`, `SNR`, `PlN`, `OCl`, `GCl`, `Exo`, `Str`), or filter by project status (`All Status`, `In Progress`, `Completed`, `Planned`).
* **`✨ Enrich` Button:** Cross-references your imported target IDs against your local OpenNGC catalog and built-in astronomical aliases to auto-populate missing friendly names (e.g., `IC 1396` → *Elephant's Trunk Nebula*) and object types.
* **Quick Status Updates:** Right-click any target in the portfolio to mark it as **`Completed`**, **`In Progress`**, or **`Planned`**, edit its metadata, or delete it.

#### Target Details & Session Micro-Management (Right Pane)
Selecting a target displays its **Integration by Filter Channel** stacked bar (showing exact hours, sub-frame counts, and percentage share per filter) above the chronological table of nights:

* **Locate & Open Raw Files on Disk:**
  * Hover over any session row to see a tooltip with the exact local folder path where those FITS files reside (e.g., `D:\Astrophoto\Sessions\2025\ExoplanetWatch\20250306\TOI-3905\lights`).
  * Click the **Folder icon (`📁`)** on the right side of the row (or right-click → **`Open Session Folder in Explorer`**) to open that directory directly in Windows Explorer.
* **Correcting Metadata Mismatches:**
  * FITS headers occasionally have a missing `FILTER` tag (resulting in `No Filter`) or an unrecognized `TELESCOP` string (`Unassigned Rig`).
  * **Double-click any session row** (or click the **Pencil icon**) to open **Edit Acquisition Session**, where you can reassign the **Rig**, change the **Filter**, toggle calibration flags (`D`, `F`, `B`, `DF`), adjust **Sub-Frames Count / Exposure**, or add session notes.

---

### Step 5: Smart Multi-Rig Night Planning & Framing

Open the **`Target Planner`** tab to build an optimized imaging schedule for tonight or any future date.

<img width="1908" height="993" alt="Smart Multi-Rig Night Planner" src="https://github.com/user-attachments/assets/831cc3ab-dfdf-4ad9-8618-154979a6004d" />

#### 1. Configure Night Parameters & Active Rigs
* Choose your **Night Date** (use `◄` / `►` to step day-by-day), verify **Lat / Lon**, and set **Min Alt (°)**.
* Check/uncheck the **Active Rigs** you plan to deploy tonight.
* Select your **Catalog Source**:
  * `Local CSV (OpenNGC) + Logbook` *(recommended — fast & 100% offline)*
  * `Online (SIMBAD / Cloud) + Logbook` *(queries public SIMBAD TAP catalog on demand)*
  * `Logbook Targets Only` *(100% offline — ideal for finishing `In Progress` multi-night projects)*
* Click **`Load Targets & Suggestions`**.

#### 2. Review Scored Candidates (Left Pane)
The planner computes astronomical darkness (`Sun alt <= -18°`), altitude curves, Moon illumination and angular separation, sensor FOV framing fill (`%`), and filter band compatibility (`Narrowband`/`Dual-Band` vs. `Broadband`, plus per-channel deficit awareness for Mono rigs)—all locally on your CPU.

* **`★ Top` Badges:** Highlights the top *N* highest-scoring targets per active rig.
* **Source Badges:** Distinguishes new `Catalog` objects from existing `Portfolio • X.Xh` targets.
* **Single-click** any target to preview its framing; **double-click** (or right-click to pick a specific rig) to add it to **Tonight's Acquisition Plan**.

<img width="1455" height="880" alt="Night Plan Sequence and Rig Assignment" src="https://github.com/user-attachments/assets/b56d0738-e011-44b4-a383-2ef31ea4da9e" />

#### 3. DSS2 Real-Sky Framing Assistant
Click any candidate or planned item to load a **DSS2 color sky survey** cutout centered on the target's J2000 coordinates (with automatic offline star-field fallback if disconnected), overlaid with your rig's exact sensor rectangle:
* Drag the **Camera Rotation (`0°–359°`)** slider to test framing orientation and check field-of-view coverage.

<img width="603" height="603" alt="DSS2 Framing Preview and Camera Rotation" src="https://github.com/user-attachments/assets/54dbc4c8-472e-41c2-b090-4e58fdac621c" />

#### 4. Night Conditions Sidebar & Sequence Export
Keep an eye on the persistent left sidebar for real-time lunar illumination, cloud cover forecast, minimum temperature, max wind speed, and exact UTC astronomical dusk/dawn times:

<img width="272" height="769" alt="Lunar Ephemeris, Weather and Darkness Sidebar" src="https://github.com/user-attachments/assets/d955a575-e411-41a3-abd0-9bff19476468" />

Once your sequence order, assigned rigs, and filter wheel selections are finalized in **Tonight's Acquisition Plan**, export locally with one click:
* **`+ Save to Logbook`:** Logs the planned sessions directly into your local database under `Planned` status.
* **`N.I.N.A. (.json)`:** Generates a ready-to-import **N.I.N.A. Sequencer** `SequentialContainer` JSON file with J2000 `RA`/`DEC` coordinates pre-populated for every target.
* **`Calendar (.ics)`:** Generates portable iCalendar events with visibility windows, coordinates, and rig details for phone/desktop reminders.

---

## 🛠️ Running from Source (For Developers)

If you want to fork the repository, inspect the code, or build your own executable:

1. **Clone / Fork the repository:**
   ```bash
   git clone https://github.com/<your-username>/AstroLogbook.git
   cd AstroLogbook
   ```
2. **Install Python dependencies (Python 3.10+):**
   ```bash
   pip install fastapi uvicorn pydantic pywebview
   ```
3. **Run the application:**
   ```bash
   python modern_app.py
   ```
4. **Building a standalone Windows `.exe` (optional, via PyInstaller):**
   ```bash
   pip install pyinstaller
   pyinstaller --noconfirm --onefile --windowed --name "AstroLogbook" --add-data "modern_ui;modern_ui" modern_app.py
   ```

---

## 🏗️ Project Architecture & Database Schema

```text
AstroLogbook/
├── modern_app.py        # FastAPI local server, REST endpoints, pywebview desktop shell
├── database.py          # SQLite schema, auto-migrations, catalog enrichment, portfolio queries
├── fits_scanner.py      # Fast 2880-byte FITS header parser, Siril folder walker & rig matcher
├── planner_engine.py    # Spherical astronomy, Moon/Weather helpers, multi-rig scoring, N.I.N.A./ICS exports
├── config.py            # Persistent config.json manager & optional IP geolocation
├── models.py            # Dataclasses & calibration bitmask helpers
├── modern_ui/
│   └── index.html       # Single-file Tailwind + Canvas frontend cockpit
├── astro_logbook.db     # Local SQLite database (auto-created next to .exe on first run)
├── config.json          # Local user settings (auto-created next to .exe on first run)
└── openngc.csv          # Local OpenNGC DSO catalog (downloaded on demand via UI)
```

### Core SQLite Tables (`astro_logbook.db`)
* `optics`, `cameras`, `filters`, `rigs` — Relational optical train definitions.
* `targets` — Unique astronomical targets (`canonical_name`, `common_name`, `target_type`, `ra_deg`, `dec_deg`, `status`, `notes`).
* `sessions` — Individual imaging nights linked to `target_id` and `rig_id`, storing `session_date`, `filter_name`, `calib_mask`, `frame_count`, `exposure_sec`, `total_integration_sec`, `rotation_angle`, `gain`, `sensor_temp`, and `folder_path`.
* `scanned_files` — Local deduplication index (`file_path`, `file_size`, `mtime`, `session_id`) ensuring instant incremental scans.

---

## 🗺️ Roadmap & Planned Improvements

* [ ] **External Drive Volume Label Tracking (`disk_label`):** Capture and store the OS volume label (e.g., `ASTRO_ARCHIVE_01`) alongside `folder_path` during FITS scanning. If an external USB drive is unplugged or remounted under a different drive letter with a mismatched volume label, display a clear warning badge and assist in relinking the root path.
* [ ] **Batch Session Editing:** Multi-select sessions in a target's logbook table to reassign rigs or filters in bulk.
* [ ] **Custom Horizon Profile:** Import local horizon altitude masks (`.hrz`) so target visibility windows account for trees, rooftops, or mountains.
* [ ] **FITS Header Inspector Modal:** Quick preview of full FITS header keywords (`GAIN`, `OFFSET`, `CCD-TEMP`, `FOCALLEN`, `XPIXSZ`) directly from a session row.