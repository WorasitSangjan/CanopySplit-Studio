# CanopySplit Studio user manual

This manual covers CanopySplit Studio from installation to exported results.
It is for people who photograph potted plants from above and want per-plant
leaf area, color, damage, and NDVI measurements. You do not need to use the
command line.

For formulas and every CSV column, see the
[README](../README.md#what-the-measurements-mean).

## Contents

- [CanopySplit Studio user manual](#canopysplit-studio-user-manual)
  - [Contents](#contents)
  - [1. How CanopySplit works](#1-how-canopysplit-works)
  - [2. Install and start](#2-install-and-start)
    - [What you need](#what-you-need)
    - [First-time setup](#first-time-setup)
    - [Everyday use](#everyday-use)
    - [Uninstall](#uninstall)
  - [3. Prepare your photos](#3-prepare-your-photos)
    - [Folder layout](#folder-layout)
    - [Filename pattern](#filename-pattern)
    - [Photography tips](#photography-tips)
  - [4. Step 1 · Measure](#4-step-1--measure)
    - [1. Select a dataset](#1-select-a-dataset)
    - [2. Run measurement](#2-run-measurement)
    - [Run](#run)
  - [5. Step 2 · Check](#5-step-2--check)
  - [6. Step 3 · Correct](#6-step-3--correct)
    - [Layout](#layout)
    - [Basic workflow](#basic-workflow)
    - [Viewing](#viewing)
    - [Unsaved changes](#unsaved-changes)
  - [7. Step 4 · Results](#7-step-4--results)
    - [Overview](#overview)
    - [Group statistics](#group-statistics)
    - [Chart](#chart)
    - [Interpreting measurements](#interpreting-measurements)
  - [8. Reopen a saved run](#8-reopen-a-saved-run)
  - [9. Output files](#9-output-files)
  - [10. Troubleshooting](#10-troubleshooting)
  - [11. Keyboard and mouse reference](#11-keyboard-and-mouse-reference)
  - [12. Quick checklist](#12-quick-checklist)

## 1. How CanopySplit works

CanopySplit runs on your own computer and opens in your web browser. Your
photos never leave your computer. For each overhead photo it:

1. Finds the pots with a trained YOLO26s detector.
2. Arranges them into a row and column grid and names them, such as `R2C5`
   for row 2, column 5.
3. Separates the visible leaves from the background and assigns each leaf
   pixel to the nearest plant along the foliage.
4. Flags plants whose leaves touch or overlap a neighbor so that you can check them.
5. Measures each plant and summarizes the results by group and day.

The app has four steps, shown as tabs across the top: **1 Measure**,
**2 Check**, **3 Correct**, and **4 Results**. Check, Correct, and Results become
available after a run finishes or a saved run is opened.

> CanopySplit was developed on maize seedlings. Before measuring a full
> experiment with another plant type or camera setup, try it on a small set of
> photos and check the results in **Check**.

## 2. Install and start

### What you need

- An Apple silicon Mac, or a 64-bit Windows PC with an Intel or AMD processor.
- About **2.5 GB** of free disk space, plus space for your photos and results.
- An internet connection for the first setup only.

### First-time setup

1. On the GitHub page, choose **Code → Download ZIP**.
2. Extract the ZIP.
   - **Mac:** double-click the ZIP in Finder.
   - **Windows:** right-click the ZIP in File Explorer and choose **Extract All**.
3. Open the extracted folder and double-click the launcher:
   - **Mac:** `start_mac.command`
   - **Windows:** `start_windows.bat`
4. When asked to set up CanopySplit Studio, choose **Install**. The launcher
   downloads Python 3.11 and the required libraries (about 314–354 MB).
   Choose **Cancel** to stop without installing anything.
5. Wait for CanopySplit Studio to open in your default browser.

![macOS setup prompt](screenshot/macos-setup-permission.png)

If macOS blocks the launcher because it was downloaded from the internet,
follow [Apple's instructions for opening downloaded software](https://support.apple.com/en-us/102445).

### Everyday use

- Double-click the same launcher each time. Once the software check passes,
  the app opens directly.
- **Keep the launcher window open** while you work. Closing it stops the app.
- When you finish, close the browser tab and then the launcher window.

### Uninstall

Close the launcher and delete the CanopySplit folder. Everything setup installed
lives inside it. **Move any photos or results you saved inside that folder
before deleting it.**

## 3. Prepare your photos

### Folder layout

Put all photos for one experiment **directly** in one folder, with no
subfolders. CanopySplit accepts JPG, JPEG, and PNG files.

```text
photos/
  day1_RGB_group1.jpg
  day1_NIR_group1.jpg   (optional)
  day2_RGB_group1.jpg
  day2_RGB_group2.jpg
```

### Filename pattern

Name each file `day<N>_<RGB or NIR>_<group>.jpg`.

| Part | Meaning | Appears in results as |
| --- | --- | --- |
| `day1` | Experiment day | `day` |
| `RGB` / `NIR` | Color photo or optional near-infrared (NoIR) photo | — |
| `group1` | Plants photographed together, such as a tray, bench, or treatment | `treatment` |

Rules:

- Use **one RGB photo per group per day**. RGB photos are required.
- NIR photos are optional. An NIR photo must have the **same day and group** as
  its RGB photo to be paired.
- Keep each group's ID **the same on every day**, so results line up over time.
- Group IDs can be any short name, such as `group1`, `bench2`, or `greenhouseA`.

### Photography tips

- Shoot from directly above, with the whole pot grid in frame. The grid fitter
  expects **four rows** by default.
- Keep the camera height, framing, and lighting consistent between days.
- Include a visible white background area. Color standardization uses it as a
  reference.
- Avoid pots cut off at the photo edge. CanopySplit marks them `edge_cut` and
  leaves them out of area summaries.
- For NIR, keep the NoIR camera as close as possible to the RGB camera
  position so that the photos can be aligned.

## 4. Step 1 · Measure

![Measure tab](screenshot/measure.png)

### 1. Select a dataset

1. Next to **Dataset folder**, click **Browse…**.
2. Navigate to your photo folder. The browser shows how many photos each folder
   contains.
3. Click **Use this folder**.

CanopySplit checks the folder right away. If it finds no RGB photos, it shows
a message such as *"No RGB photos found. Use names like day1_RGB_group1.jpg."*
Rename the files and choose the folder again.

### 2. Run measurement

**Pot top diameter.** Enter the outer diameter across the top rim of your pots,
then choose **cm (Metric)** or **in (US)**. CanopySplit uses this to convert
pixels to physical area. Area is reported in the square of the unit you choose
(cm² or in²). Use the same diameter for every pot in the dataset.

**Measurements and statistics.** CanopySplit always calculates all four
measurement groups:

| Group | What you get |
| --- | --- |
| Leaf area | Pixels, physical area, and fraction of pot area |
| Color and greenness | Relative RGB, VARI, GLI, NGRDI, ExG |
| Leaf damage | Damaged area and area by damage color (yellow, pink-red, brown) |
| Near-infrared | Relative NIR and NDVI, only where an RGB/NIR pair is usable |

These settings control which **group statistics** appear in the summary:

- With **Statistics for** set to *Default for all measurements*, tick the
  statistics you want: **Mean**, **Median**, **Minimum**, **Maximum**.
- Tick **Percentiles** and enter up to three values from 0 to 100, such as
  10, 50, and 90.
- To use different statistics for one measurement, choose it in
  **Statistics for** and change its ticks. Click **?** to read its definition.
  Click **Use defaults** to discard that custom choice.

**Location to save results.** Leave it as *Automatic* to save to
`results/<dataset-folder>/` beside the CanopySplit folder, or click
**Browse…** and choose another folder, then **Save here**.

> Choose a **new** results folder when you measure a different set of photos, so
> earlier results and corrections are not mixed in.

### Run

Click **Run**. A progress log appears under the button. Processing time
depends on the number of photos and your computer's speed.

When it finishes, a message tells you how many photos need a manual check.
Click **Review in Check** to continue.

If the **Run** button says *Checking setup…* or a yellow *Setup needs attention*
box appears, see [Troubleshooting](#10-troubleshooting).

## 5. Step 2 · Check

![Check tab](screenshot/check.png)

Use Check to look at every photo and confirm that pots are named correctly and
leaves are assigned to the right plants.

**Photo list (left).** Every photo in the run. Labels show its status:

- **check** — at least one plant was flagged for overlapping leaves.
- **corrected** — you have saved a correction for this photo.
- **tray total only** — more than 85% of the plants are flagged. The leaves are
  too crowded to tell plants apart, even if the colors look tidy. Use the total
  leaf area in `summary/tray_totals.csv`. You do not need to correct these photos.

**Reading the overlay.**

- A **box** marks each detected pot, with its ID (`R2C5` = row 2, column 5).
- Leaves shaded in the **same color** belong to the same plant.
- A **red pot ID** marks a plant flagged for a manual check.

Look for:

- Pots that are missing, doubled, or named in the wrong row or column.
- Leaves colored as a neighboring plant, especially where foliage crosses.
- Background, soil, or pot rims picked up as leaf.

**Navigation.** Use the arrow buttons or the **←** and **→** keys to move
between photos.

**Aligned NoIR.** For photos with an NIR pair, click **Aligned NoIR** to see the
NoIR photo with the RGB leaf outlines on top.

- Check that the outlines sit on the leaves. Large shifts mean the alignment
  failed or is poor, so treat that photo's NIR and NDVI values with caution.
- **Orange** marks leaf pixels rejected by the contrast filter. A plant needs at
  least 50 usable pixels for an NIR value.
- A status line explains when NIR is unavailable, for example *"No paired NoIR
  photo for this image"* or *"NoIR alignment failed"*.

If a photo needs fixing, click **Correct this photo**.

## 6. Step 3 · Correct

![Correct tab](screenshot/correct.png)

Correct lets you reassign leaves between plants by hand. Corrections change
which pixels belong to which plant. They do not add leaf that was never
detected.

### Layout

- **Photos to check (left):** flagged photos and how many plants in each need
  attention. Saved photos show **corrected**.
- **Workspace (center):** the photo with colored leaf assignments.
- **Plants (right):** every plant with its color, pixel area, and a red **!** if flagged.

### Basic workflow

1. **Select the plant** the leaf should belong to. Click it in the **Plants**
   list, or hold **Alt** (Option on Mac) and click on one of its leaves.
2. Choose a tool and fix the leaf:
   - **Piece (P):** click a wrongly colored leaf segment to give the whole piece
     to the selected plant. This is the fastest fix and works for most cases.
   - **Brush (B):** paint along a leaf to give the painted pixels to the
     selected plant. Use it where two leaves cross and a piece is split wrongly.
   - **Remove (R):** paint over pixels to take them away from every plant, such
     as weeds, algae, labels, or reflections picked up as leaf.
3. Adjust brush size with the slider or the **[** and **]** keys.
4. Click **Save photo** (Ctrl+S / ⌘S).

> Click **Save photo** even when the automatic result was already right. This
> marks the flagged plants as reviewed, so they count as `reliable` in the results.
> Photos marked **tray total only** are the exception: their plants stay `reliable = no`.

After saving, a **Next photo →** link takes you to the next flagged photo.
*All photos checked* appears when none remain.

### Viewing

| Action | How |
| --- | --- |
| Zoom | Mouse wheel |
| Pan | Right-drag, middle-drag, or hold **Space** and drag |
| Fit photo to window | **F** |
| Hide or show the colored overlay | **H** |
| Undo last edit | **Undo** or Ctrl+Z / ⌘Z |

Hide the overlay with **H** to see the original leaf edges, then press **H**
again to continue editing.

### Unsaved changes

If you switch photos, tabs, or recalculate with unsaved edits, CanopySplit asks
before discarding them. Corrections are stored in the run's `corrections/`
folder only after you click **Save photo**.

## 7. Step 4 · Results

![Results tab](screenshot/results.png)

### Overview

The top card shows counts for **Photos**, **Plant measurements**,
**Still to check**, and **Corrected by hand**, plus the results folder path.

**Recalculate with corrections.** After saving corrections, click this button
to rebuild measurements, previews, and summaries. Results do not include saved
corrections until you recalculate. A banner at the top of the app reminds you
when corrections are waiting.

Click **Download per-plant CSV** to get `traits.csv`, with one row per plant per photo.

### Group statistics

Choose a **Measurement** to see a table of the selected statistics for each
group and day. Click **?** for its definition. Click **Download summary CSV** to
get `summary.csv`.

How the table is built:

- Counts (`n`) show plants with a valid value for that measurement.
- **P** marks a percentile column.
- Groups with **fewer than five eligible plants** on a day are left out.
- Area statistics skip pots cut off at the photo edge.
- Blank cells mean the value could not be calculated, for example NDVI without
  an NIR photo.

### Chart

Choose a **Measurement** and a **Statistic** to plot it across experiment days,
with one line per group. When you selected at least two percentiles, the chart
also shows a shaded range between the lowest and highest. Charts are saved as
`summary/summary_*.png`.

### Interpreting measurements

| Measurement | Use with care because… |
| --- | --- |
| Leaf area | It is the area **visible from above**. Leaves hidden under other leaves are not counted. |
| Color indices | They depend on a usable white reference. They suit comparisons within one setup better than across setups. |
| Visible damage | It uses a color rule: leaf pixels with Excess Green ≤ 20 count as damaged. Natural pigment, such as purple maize, and lighting can affect it. |
| Relative NIR / NDVI | Values are **relative** to your camera and lighting. Compare them within one experiment and check alignment first. |

## 8. Reopen a saved run

1. In **Measure**, go to **Open saved results** and click **Browse…**.
2. Choose the run's results folder. The picker lists **Recent results** at the top.
3. Click **Open results**. The run opens in **Check**.

To make corrections or recalculate, the **original photo folder must still be
available** at the same location. If it has moved, a warning appears. Move the
photos back, or recalculate from the command line with `--photos`. See the
README's *Command line* section.

## 9. Output files

All files go in the results folder (default `results/<dataset-folder>/`).

| File or folder | Contents |
| --- | --- |
| `traits.csv` | One row per plant per photo, with every measurement |
| `summary/summary.csv` | Selected statistics for each group and day |
| `summary/summary_*.png` | One chart per measurement |
| `summary/tray_totals.csv` | Total leaf area of all measured pots in each photo |
| `qc_images/` | Review overlays, including NoIR previews when available |
| `corrections/` | Your saved leaf-assignment edits |

Useful quality columns in `traits.csv`:

| Column | Meaning |
| --- | --- |
| `reliable` | `no` means the plant was flagged for overlap and never reviewed, or the photo is `tray_total_only`. Filter or review these. |
| `tray_total_only` | `yes` means the photo is too crowded for single-plant values. Use `summary/tray_totals.csv`. |
| `mask_source` | `auto` (automatic) or `manual` (your correction) |
| `edge_cut` | `yes` means the pot is partly outside the photo |
| `nir_valid_frac` | Share of the leaf usable for NIR after filtering |

For the full list of columns and formulas, see the README section
[CSV columns and formulas](../README.md#what-the-measurements-mean).

## 10. Troubleshooting

| Problem | What to do |
| --- | --- |
| The launcher window closes or says *could not start* | Open the launcher again. First-time setup needs an internet connection. |
| *Automatic setup requires an Apple silicon Mac* | Intel Macs are not supported by the automatic setup. Use the command-line route in the README with Python 3.11. |
| macOS will not open `start_mac.command` | Follow [Apple's instructions](https://support.apple.com/en-us/102445) to approve it. |
| The browser did not open | Look in the launcher window for the local address and open it in your browser. |
| **Setup needs attention** / *Required libraries* | Close the app and reopen the launcher. It reinstalls the required versions. Then click **Check again**. |
| *No JPG, JPEG, or PNG photos found* | Photos must be directly in the chosen folder, not in subfolders. |
| *No RGB photos found* | Rename the files to the `day1_RGB_group1.jpg` pattern. |
| Pots are missing or have the wrong IDs | Check the framing. The grid expects four rows by default. Retake or crop photos where rows or columns are missing. |
| Many plants are flagged | Overlap is common in older plants. Use **Piece** first, then **Brush** for crossing leaves. |
| NDVI is blank for a photo | Check the NIR filename matches the RGB day and group, then open **Aligned NoIR** in Check to see whether alignment failed. |
| *Photos without measurable pots* in Results | No pots were detected in those photos. Check the photos themselves. |
| Results don't reflect my corrections | Click **Recalculate with corrections** in Results. |
| *The original photo folder is needed…* | Move the photos back to their original location, then reopen the run. |
| The app stopped responding | Make sure the launcher window is still open. Close the browser tab, close the launcher, and start again. Saved corrections are kept. |

## 11. Keyboard and mouse reference

**Check**

| Key | Action |
| --- | --- |
| ← / → | Previous / next photo |

**Correct**

| Key or mouse | Action |
| --- | --- |
| P | Piece tool |
| B | Brush tool |
| R | Remove tool |
| [ / ] | Smaller / larger brush |
| Alt+click (Option+click on Mac) | Select the plant under the cursor |
| Mouse wheel | Zoom |
| Right-drag, middle-drag, or Space+drag | Pan |
| F | Fit photo to window |
| H | Hide / show colored overlay |
| Ctrl+Z / ⌘Z | Undo |
| Ctrl+S / ⌘S | Save photo |

## 12. Quick checklist

- [ ] Photos are in one folder, named `dayN_RGB_group.jpg`, with optional
      `dayN_NIR_group.jpg` pairs.
- [ ] Pot top diameter and unit are correct.
- [ ] Statistics and a new results folder are chosen, then **Run**.
- [ ] Every photo is reviewed in **Check**, including **Aligned NoIR** if you use NDVI.
- [ ] Every flagged photo is corrected and **saved** in **Correct**.
- [ ] **Recalculate with corrections** has been clicked in **Results**.
- [ ] `traits.csv` and `summary/summary.csv` are downloaded. Rows with
      `reliable = no` are filtered or reviewed.
