# Estuarine Habitat Validator — User Guide

A QGIS panel and toolbar for recording estuarine habitat observations in the field — seagrass, mangrove, and saltmarsh — with live GPS capture, transect recording, and direct-to-GeoPackage storage.

---

## Contents

1. Before you start
2. Working with the data — important
3. Opening the panel
4. Understanding the panel
5. How location works
6. Recording points — detailed capture
7. Recording points — quick capture
8. Switching between quick and detailed
9. Undoing a point
10. Recording transects
11. Adding comments
12. Managing points
13. Where your data goes
14. Troubleshooting

---

## 1. Before you start

Two things must be in place before the tool will record data:

**Save your QGIS project.** The tool stores observations in a GeoPackage created in the same folder as your project file. If the project has never been saved, the tool will prompt you to save first.

**Connect your GPS.** Open the GPS panel via **View → Panels → GPS Information** and connect your device there. The habitat tool reads its position from this connection — it does not connect to the GPS itself. Confirm the GPS panel is showing a live, updating position before you rely on it in the field.

[SCREENSHOT: QGIS GPS Information panel showing a live fix]

---

## 2. Working with the data — important

**The validation GeoPackage is the source of truth for your field observations.** It should only ever be written to by the validation tool itself, during data capture.

Do not edit `Validation_Data.gpkg` by hand — not in the attribute table, not in an edit session, not with the field calculator. Each layer's `id` field is managed by the tool, and manual edits can also cause a save to fail in the field (see Troubleshooting).

If you need to clean, correct, reclassify, or analyse the data, **work on a copy**: export the layer (right-click the layer → **Export → Save Features As**) to a new file and edit that. This keeps the captured record intact and traceable, and means any downstream changes can always be related back to what was actually recorded in the field.

---

## 3. Opening the panel

The tool adds a toolbar with three controls: the **panel icon** (a record sheet with a green check), **Start Transect**, and **Stop Transect**.

Click the panel icon to open the habitat panel, docked to the right-hand side of the window.

[SCREENSHOT: toolbar with the three controls labelled]

When the panel opens it connects to the GPS automatically. The live position shows at the top of the panel and updates continuously. Closing the panel returns the cursor to the normal pan tool.

[SCREENSHOT: the full panel open on the right of QGIS]

---

## 4. Understanding the panel

The panel is arranged top to bottom:

- **Capture** — the live GPS position, the Mark Location and Map Click buttons, and the Quick Capture toggle
- **Status bar** — shows your current habitat selection, or confirms a saved record
- **Seagrass** — habitat buttons for seagrass classes
- **Mangrove / Saltmarsh** — habitat buttons for mangrove and saltmarsh classes
- **Comments** — free-text field with quick-insert word buttons
- **Bottom row** — Clear All, Cancel Point, Undo, and Add Record

[SCREENSHOT: panel with each section labelled]

---

## 5. How location works

GPS is the location source at all times while the panel is open — there is no need to switch it on. The live position updates every second at the top of the panel.

For the occasional point at a location you can see but can't physically reach with the boat, use **Map Click** as a one-off override. Press it, then click the map once where the observation is — that click sets the point's location. The GPS stays connected the whole time; Map Click doesn't turn it off.

If no GPS is connected, the panel shows a notice in place of the live position. You can still record points using Map Click, and the tool will warn you rather than save a bad point if you try to Mark Location or Quick Capture without a fix.

[SCREENSHOT: capture section showing the live GPS position]

[SCREENSHOT: capture section showing the no-GPS notice]

---

## 6. Recording points — detailed capture

This is the standard workflow, giving you full control over each point. It is how the tool behaves whenever Quick Capture is off.

**Step 1 — Set the location.**
Press **Mark Location** when you are at the sighting spot. The coordinates lock at that moment and the button changes to show the location is marked. Because the location is captured when you press Mark Location — not when you save — the recorded position stays accurate even if the boat drifts while you enter the rest of the details.

For an unreachable location, press **Map Click** and click the map instead.

[SCREENSHOT: Mark Location button in its marked state]

**Step 2 — Select the habitat.**
Tap one button from the Seagrass or Mangrove / Saltmarsh groups. The selected button turns green and the status bar shows the full habitat name. Only one habitat can be selected per point.

[SCREENSHOT: a habitat button selected (green) with the status bar showing the name]

**Step 3 — Add comments (optional).**
Type in the Comments box, or use the quick-insert word buttons. See Section 11.

**Step 4 — Save.**
Press **Add Record**. The point is written to the GeoPackage and appears on the map with its label. The form clears, ready for the next observation.

[SCREENSHOT: a saved point on the map with its label visible]

---

## 7. Recording points — quick capture

Quick Capture is for moving along a transect and recording what's present as fast as possible. It trades the safeguards of detailed capture for speed.

**To turn it on:** press **Quick**. The button turns orange and the status bar shows an orange banner confirming Quick Capture is active.

[SCREENSHOT: panel with Quick Capture on — orange button and banner]

**How it works:** with Quick Capture on, tapping any habitat button saves a point immediately at your current GPS position, with no comment. There is no Mark Location step and no Add Record step — one tap is the whole action. The point appears on the map with its label straight away.

**Things to know:**

- Quick Capture uses the live GPS position. If there's no fix, the tool warns you instead of saving a bad point.
- Points captured this way have no comments — there is no opportunity to add them.
- A brief delay prevents an accidental double-tap from recording two points.
- Because a single tap records a point, take care not to brush a habitat button unintentionally while this mode is on.
- Quick Capture is off when you open the panel — you turn it on deliberately when you want it. This keeps you from recording points by accident before you mean to.

---

## 8. Switching between quick and detailed

Quick Capture is a toggle, not a separate mode you have to swap into and out of. It simply changes what tapping a habitat button does:

- **Quick off** — a habitat tap *selects* the habitat, and you complete the point with Mark Location and Add Record (detailed capture).
- **Quick on** — a habitat tap *saves* a point immediately at the GPS position.

The **Quick** button turns it on and off. You don't need to press Mark Location to "enable" detailed capture — detailed capture is simply how the tool behaves whenever Quick is off.

**Placing one considered point while Quick is on.** If you want to record a single careful point — press **Mark Location** (or **Map Click** for an unreachable spot) — Quick Capture automatically **pauses**. The Quick button greys out and shows a paused state, and the status bar confirms it. While paused, habitat taps *select* rather than save, so you can pick a habitat, add comments, and save that one point normally.

Quick Capture resumes on its own as soon as that point is finished:

- Press **Add Record** to save it → Quick returns to on.
- Press **Cancel Point** to abandon it → Quick returns to on.

You don't need to turn Quick back on manually — it's held in the paused state until the considered point is resolved, then it comes back automatically. You also can't toggle Quick by hand while a point is in progress; it resumes on its own. The panel layout stays the same throughout, so nothing moves under your finger.

[SCREENSHOT: Quick Capture button in its greyed, paused state, with Mark Location showing as marked]

---

## 9. Undoing a point

The **Undo** button removes the most recently saved point. This is for immediate correction — "that last one was wrong."

- It removes only the single most recent point, saved this session.
- Once you've undone a point, there's nothing further to undo until you save another.
- It does not reach back to points from earlier sessions — reopen a project tomorrow and there's nothing to undo. For older data, follow the copy-and-edit approach in Section 2.
- Undo only affects points, never transects.

[SCREENSHOT: the Undo button in the bottom row]

---

## 10. Recording transects

A transect records your GPS track as a continuous line while you move — useful for logging a run along a shoreline or across a bed.

**To record:**

1. Make sure the habitat panel is open and the GPS is showing a live position (the transect tool uses the same GPS connection).
2. Press **Start Transect** on the toolbar. A track begins drawing on the map as you move, and every GPS fix is recorded as a point on the line.
3. Press **Stop Transect** when you reach the end. The line is saved to the transects layer and appears on the map.

**Things to know:**

- Transects are numbered automatically, with a start time, end time, and the number of points recorded.
- You can still record habitat points while a transect is recording — the two run independently.
- A transect stopped immediately after starting (too few points to form a line) is discarded with a notice.
- If you close the panel while a transect is recording, it is stopped and saved automatically.

[SCREENSHOT: a transect line being recorded, track on the map]

---

## 11. Adding comments

The Comments box accepts free text. Below it, quick-insert buttons add common terms with a single tap — species names, density terms (Dense, Medium, Sparse), and substrate words. Each tap appends the word to whatever is already in the box.

The **Clear** button in the comment area empties the box.

Comments are combined with the habitat name in the point's map label — for example, a Posidonia point with the comment "Dense patch" is labelled *Posidonia Dense patch*.

[SCREENSHOT: comments box with text and the quick-insert buttons below]

---

## 12. Managing points

| Button | Effect |
| --- | --- |
| **Clear** (in the Seagrass group) | Clears the habitat selection only. Location and comments are untouched. |
| **Clear All** | Clears the habitat selection and the comments, but keeps the marked location. Use this to re-enter details for the same spot. |
| **Cancel Point** | Abandons the current point entirely — clears the habitat, comments, and the marked location. GPS keeps running, and Quick Capture resumes if it was paused. |
| **Undo** | Removes the most recently saved point (this session only). See Section 9. |
| **Add Record** | Saves the current point to the GeoPackage. |

---

## 13. Where your data goes

All observations are saved to a GeoPackage named **Validation_Data.gpkg**, created in the same folder as your QGIS project. It holds two layers:

- **Validation_Data** — the habitat points
- **Validation_Transects** — the recorded transect lines

Each point stores:

| Field | Content |
| --- | --- |
| habitat | The full habitat description |
| comments | Your free text and quick-insert terms |
| longitude / latitude | The recorded position (WGS84) |
| timestamp | The date and time of the record |
| source | Whether the point came from GPS or a map click |

Each transect stores an id, start time, end time, and the number of points in the line.

The data is written immediately on each save, so nothing is lost if QGIS closes unexpectedly. When you reopen the project on a later field day, the existing layers load automatically and new observations are added to the same file.

Both layers carry their own styling, embedded in the GeoPackage so it travels with the data if the file is opened elsewhere or shared with a colleague. Points are labelled with the habitat and comment, styled for readability on aerial imagery; transects are drawn as a coloured line.

Remember that this file is the source of truth (Section 2) — edit copies, never the original.

---

## 14. Troubleshooting

**"Please save your QGIS project first."**
The project has not been saved to disk. Save it, then try again.

**The panel shows a no-GPS notice.**
No active GPS connection was found. Open **View → Panels → GPS Information**, connect your device there, and confirm it shows a live position. The panel picks it up automatically within a few seconds. You can still record points using Map Click in the meantime.

**The live position isn't updating.**
If you disabled and re-enabled the GPS in QGIS, the tool reconnects automatically within a few seconds. If it still isn't updating, check the GPS Information panel is showing a live fix — the tool can only display what QGIS itself is receiving.

**A "no GPS fix" warning when pressing Mark Location, a habitat button in Quick Capture, or Start Transect.**
No position is available yet. Wait for the GPS to acquire a fix (visible in the panel's live position line) and try again.

**A habitat button records a point instantly instead of highlighting.**
Quick Capture is on. Turn it off with the **Quick** button, or mark a location first (which pauses Quick), to return to detailed capture.

**The Quick Capture button is greyed and shows a paused state.**
You've marked a location — by Mark Location or Map Click — while Quick Capture was on. Finish that point (Add Record) or press Cancel Point, and Quick Capture resumes automatically. You can't turn Quick back on by hand while a point is in progress; it comes back on its own.

**"Start Transect" won't do anything / warns about GPS.**
Transect recording needs a live GPS position and the panel open. Confirm the panel is open and the live position is showing, then try again.

**An error when saving a point, after the data was edited in the attribute table.**
The validation data should not be edited by hand — see Section 2. The tool manages each layer's `id` field, and typing into the `id` column or leaving a layer in an active edit session can cause a save to fail. Make sure no layer has the edit pencil active, check the `id` column hasn't had text entered into it, and save again. If you need to change captured data, work on a copy as described in Section 2.

**Points or transects aren't appearing on the map.**
Confirm the project is saved and that the Validation_Data and Validation_Transects layers are present in the Layers panel. The layers are created the first time you save a point or a transect, not when the panel opens.