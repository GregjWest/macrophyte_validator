# QGIS Estuarine Habitat Validator

A QGIS dock panel plugin for field validation of estuarine macrophyte habitats — seagrass, mangrove, and saltmarsh — with live GPS support, GPS transect recording, and persistent GeoPackage storage.

Developed for coastal habitat mapping in NSW estuaries.

---

## Features

- Dockable panel that stays visible while mapping
- Single habitat selection across Seagrass and Mangrove/Saltmarsh button groups
- GPS as the always-on location source, with a one-shot map-click override for locations that can't be physically reached
- Detailed capture (Mark Location → select habitat → add comments → save) for considered observations
- Quick Capture mode for rapid recording — a habitat tap saves a point instantly at the GPS position
- Quick Capture and detailed capture coexist: arming a map-click placement pauses Quick for that one point, then resumes automatically
- Explicit Mark Location step captures the position at the moment of sighting, preventing spatial drift while attributes are entered
- Undo for the most recently saved point (single level, this session, points only)
- Transect line recording — Start/Stop from the toolbar logs your GPS track as a continuous line feature
- Per-vertex timestamped points captured alongside each transect to a separate, non-displayed layer, using GPS **UTC** time, so a transect can be correlated with time-synced field data (e.g. GPS-synced GoPro video)
- Automatic GPS reconnection if the connection is disabled and re-enabled in QGIS
- Persistent no-GPS notice when no device is connected, with per-action warnings if GPS is required
- Free-text comments with quick-insert word buttons (species, density, substrate)
- Habitat values recorded using full descriptive terms via a lookup dictionary
- Points and transects saved immediately to a GeoPackage alongside the QGIS project file
- Layers persist across sessions — reload automatically on subsequent field days
- Point and transect styling embedded from bundled QML files, so styling travels with the data
- Pending point marker on the map canvas before committing a record
- Cursor restores to the default pan tool when the panel is closed

---

## Requirements

- QGIS 3.30 or later, including QGIS 4.x (single codebase supports both Qt5 and Qt6 builds)
- Python 3.x (bundled with QGIS)
- A GPS device connected via the QGIS GPS Panel for live GPS capture

Tested on QGIS 3.44 LTR (Qt5) and QGIS 4.x (Qt6) on Windows.

---

## Installation

### Method 1 — Install from ZIP

1. Download or clone this repository
2. Zip the folder contents so the zip contains these files at the root:
   - `__init__.py`
   - `macrophyte_plugin.py`
   - `macrophyte_dock.py`
   - `metadata.txt`
   - `icon.png`
   - `validation_style.qml`
   - `transect_style.qml`
3. In QGIS: **Plugins → Manage and Install Plugins → Install from ZIP**
4. Browse to the zip file and click **Install Plugin**
5. Enable the plugin in the **Installed** tab

### Method 2 — Manual installation

Copy the plugin folder directly to your QGIS plugins directory. Note that QGIS 4 uses a separate profile folder (`QGIS4`) from QGIS 3 (`QGIS3`):

- **Windows (QGIS 3):** `C:\Users\<username>\AppData\Roaming\QGIS\QGIS3\profiles\default\python\plugins\`
- **Windows (QGIS 4):** `C:\Users\<username>\AppData\Roaming\QGIS\QGIS4\profiles\default\python\plugins\`
- **Linux:** `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/`
- **macOS:** `~/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins/`

Restart QGIS and enable the plugin under **Plugins → Manage and Install Plugins → Installed**.

---

## Usage

### Setup

1. Save your QGIS project file — the plugin stores data in a GeoPackage (`Validation_Data.gpkg`) created alongside the `.qgz` project file
2. Connect your GPS device via **View → Panels → GPS Information** — the plugin reads its position from this connection
3. Click the **Estuarine Habitat Validation** toolbar icon to open the panel

When the panel opens it connects to the GPS automatically and shows the live position. GPS stays on the whole time the panel is open. If no GPS is connected, the panel shows a notice and remains usable for map-click placement.

### Location sources

| Source | How it works |
| --- | --- |
| **GPS** (default) | The panel shows your current position, updating continuously. Mark Location and Quick Capture both use this. |
| **Map Click** | A one-shot override for a single point somewhere you can't reach. Press **🖱 Map Click**, click the map once, and the location is set from that click. GPS stays connected throughout. |

### Detailed capture

The standard workflow, giving full control over each point:

1. Press **📍 Mark Location** at the sighting spot (or use Map Click for an unreachable location). The coordinates lock at that moment, so boat drift during data entry doesn't affect accuracy.
2. Select a habitat from the Seagrass or Mangrove/Saltmarsh buttons
3. Optionally add comments
4. Press **▶ Add Record** — the point is saved and appears on the map with its label

### Quick Capture

For rapid recording while moving. Press **⚡ Quick** to turn it on; a habitat tap then saves a point instantly at the current GPS position, with no comment. Press it again to turn it off.

Quick Capture and detailed capture work together — if you press **🖱 Map Click** while Quick is on, Quick pauses (shown greyed as "paused") for that single manual placement, then resumes automatically once you save or cancel the point.

### Undo

Press **Undo** to remove the most recently saved point. This is single-level (only the last point) and session-only — reopening the project on a later day leaves nothing to undo. Undo affects points only, never transects.

### Transect recording

A transect records your GPS track as a continuous line while you move along it — for example a run along a shoreline or across a bed. Transect recording uses the same GPS connection as the panel, so the panel must be open and showing a live position.

1. Press **▶ Start Transect** on the toolbar. A track begins drawing on the map, and every GPS fix is added as a vertex on the line.
2. Press **⏹ Stop Transect** at the end. The line is saved to the `Validation_Transects` layer and appears on the map.

Alongside the visible line, every GPS fix is also written as a **timestamped point** to a separate `Validation_Transect_Points` layer. These points are **not drawn on the map** and do not appear in the Layers panel — they are stored only for later analysis, so a transect can be matched against time-synced field data such as GPS-synced GoPro video. Each point carries the `transect_id` of its line, a `seq` number giving its order along the track, and the GPS fix time in **UTC**.

Notes:

- Transects are numbered automatically, with a start time and end time (both UTC) and the vertex count.
- You can still record habitat points while a transect is recording — the two run independently.
- A transect stopped immediately after starting (too few points to form a line) is discarded with a notice, and no vertex points are kept.
- Closing the panel while a transect is recording stops and saves it automatically.

### Toolbar actions

| Action | Effect |
| --- | --- |
| **Estuarine Habitat Validation** (icon) | Shows or hides the panel |
| **▶ Start Transect** | Begins recording a GPS transect line (requires the panel open and a live GPS position) |
| **⏹ Stop Transect** | Ends and saves the current transect (enabled only while recording) |

### Panel buttons

| Button | Action |
| --- | --- |
| **📍 Mark Location** | Locks the current GPS position for a detailed-capture point |
| **🖱 Map Click** | Arms a one-shot map click to place a single point at an unreachable location |
| **⚡ Quick** | Toggles Quick Capture (GPS position, instant save on habitat tap) |
| **Clear** (seagrass group) | Clears the habitat selection only |
| **Clear All** | Clears habitat and comments, keeps the marked location |
| **Undo** | Removes the most recently saved point (this session, points only) |
| **✕ Cancel Point** | Abandons the current point entirely, including the marked location. GPS keeps running. |
| **▶ Add Record** | Saves the point to the GeoPackage |

---

## Data

All data is saved to `Validation_Data.gpkg` in the same folder as the QGIS project file. The GeoPackage holds three layers.

### `Validation_Data` — habitat points

| Field | Type | Content |
| --- | --- | --- |
| id | Integer | Auto-incrementing record ID |
| habitat | String | Full habitat description (e.g. `Sparse Posidonia`) |
| comments | String | Free text and quick-insert terms |
| longitude | Double | WGS84 longitude |
| latitude | Double | WGS84 latitude |
| timestamp | String | Date and time of record (yyyy-MM-dd HH:mm:ss) |
| source | String | `GPS` or `Manual` |

### `Validation_Transects` — transect lines

| Field | Type | Content |
| --- | --- | --- |
| id | Integer | Auto-incrementing transect ID |
| start_time | String | Recording start, UTC ISO 8601 (e.g. `2026-12-03T01:13:45Z`) |
| end_time | String | Recording end, UTC ISO 8601 |
| vertex_count | Integer | Number of vertices in the line |

### `Validation_Transect_Points` — timestamped vertices (not displayed)

One point per GPS fix along a transect, written to the GeoPackage but not loaded onto the map. Stored for later correlation with time-synced data.

| Field | Type | Content |
| --- | --- | --- |
| id | Integer | Auto-incrementing point ID |
| transect_id | Integer | The `id` of the transect line this point belongs to |
| seq | Integer | Order of the point along the line (1, 2, 3 …) |
| utc_time | String | GPS fix time, UTC ISO 8601 (e.g. `2026-12-03T01:13:45Z`) |
| longitude | Double | WGS84 longitude |
| latitude | Double | WGS84 latitude |

Because the vertex times are UTC, they align directly with the UTC timestamps on GPS-synced GoPro video — no local-time offset to reconcile. To work with these points, open the `Validation_Transect_Points` layer from the GeoPackage (e.g. via the Browser panel) and export to GPX or CSV; filter by `transect_id` and sort by `seq` to isolate a single transect.

All layers reload automatically when the project is reopened on subsequent field days, and new records are appended to the same file.

---

## Label and line styling

Point labels combine the `habitat` and `comments` fields (e.g. `Posidonia Dense patch`, or just `Posidonia` when there is no comment). Their appearance is defined in `validation_style.qml`. Transect lines are styled by `transect_style.qml`. Both QML files are bundled with the plugin.

When a new `Validation_Data.gpkg` is created, these styles are loaded and embedded into the GeoPackage itself (in its `layer_styles` table), so the styling travels with the data file. The `Validation_Transect_Points` layer is intentionally unstyled and not displayed.

To change an appearance, edit the layer's styling in **Layer Properties**, then **Style → Save Style → As QGIS QML File**, saving over the matching `.qml` in the plugin folder. New GeoPackages will pick up the revised style.

---

## Habitat lookup

Button labels are kept short for field use. The full descriptive value recorded in the `habitat` field is defined in `HABITAT_VALUE_MAP` in `macrophyte_dock.py`. Edit this dictionary to customise habitat terminology without changing the button layout.

---

## Development

Built with PyQGIS. The codebase targets both Qt5 (QGIS 3.30+) and Qt6 (QGIS 4.x) — enums use the fully-qualified scoped form that works on both, and a small compatibility shim handles the `QVariant` → `QMetaType` field-type change.

For development, open the repo folder in VSCode.

> **Note:** restart QGIS rather than using Plugin Reloader when changing anything that touches signal connections, the dock, or GPS handling. Plugin Reloader can leave stale object references that cause hard-to-diagnose behaviour; a full restart avoids this.

Contributions and issues welcome via GitHub.

---

## Licence

Released under the **GNU General Public License v3.0 or later**. See [LICENSE](LICENSE) for the full text.
