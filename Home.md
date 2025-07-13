# MP3 Metadata Exporter – User Guide

**Version 1.0.0**

---

## What is MP3 Metadata Exporter?

MP3 Metadata Exporter is a desktop application that extracts ID3-tag metadata from MP3 files and exports it to JSON format. This is useful for:

- Creating music library databases  
- Analyzing your music collection  
- Preparing data for music-scheduling applications  

---

## Features

- Extract metadata from MP3 files (artist, album, title, genre, year, duration)  
- Preview metadata with configurable sample sizes (1–100 tracks)  
- Export to JSON format with automatic file saving  
- Handle files with missing or incomplete metadata  
- Fallback to filename parsing when tags are missing  
- Progress tracking for large libraries  
- Configurable output directory settings  
- Settings persistence between sessions  

---

## How to Use

### Step 1: Configure Settings (Optional)

1. Click the **⚙️ gear icon** next to the **Export JSON** button  
2. Set the number of tracks to preview (1–100, default: 10)  
3. Choose an output directory for JSON files (optional)  
4. Click **Save** to apply your settings  

### Step 2: Preview Your Library

1. Click the **Preview Library** button  
2. Select the folder containing your MP3 files  
3. Wait for the scan to complete (processes only the configured number of tracks)  
4. Review the metadata in the preview table  

### Step 3: Export to JSON

1. Click the **Export JSON** button  
2. If you haven’t selected a folder yet, choose the folder containing your MP3 files  
3. The app will automatically save the JSON file to your configured output directory  
4. Wait for the export to complete (processes all MP3 files in the folder)  

---

## Settings

### Tracks to Preview

Controls how many tracks are shown in the preview table. The app randomly samples this many tracks from your library for quick previewing, keeping previews fast even for large collections.

### Output Directory

Set your preferred directory for saving JSON export files. If left empty, the app will save the JSON file alongside your MP3 files.

---

## Output Format

The exported JSON file contains an array of track objects with this structure:

```json
[
  {
    "path":     "Baby Billy Freeman - There'll Come a Payday (Live at Zion's Landing) - There'll Come a Payday.mp3",
    "title":    "There'll Come a Payday",
    "artist":   "Baby Billy Freeman",
    "album":    "There'll Come a Payday (Live at Zion's Landing)",
    "genre":    ["Church", "Gospel"],
    "year":     2023,
    "duration": 127
  }
]
```

## Tips

- **Large Libraries:** Exporting large folders may take time. Use Preview mode for a quick sample, then run full export when ready.  
- **Missing Metadata:** If a file’s ID3 tags are incomplete, the app attempts to parse information from the filename (e.g., `Artist – Title`).  
- **File Organization:** For best results, arrange your MP3s in folders by artist or album before running the export.  
- **Settings Persistence:** Your preferences are saved automatically and remembered on next launch.  

---

## Supported File Formats

- MP3 files (`.mp3`)  
- ID3v1 and ID3v2 tags  

---

## System Requirements

- **Windows:** 10 or later  
- **macOS:** 10.14 or later - in future release
- **Linux:** Ubuntu 18.04 or later (or equivalent)  
- **RAM:** Minimum 4 GB  
- **Disk:** Minimum 100 MB free space  

---

## Getting Help

- **Website:** https://fillll.com  
- **GitHub Issues:** https://github.com/fillll-music/mp3-metadata-exporter/issues  
- **Email:** dev@fillll.com  

---

© 2025 Fillll. All rights reserved.  
MP3 Metadata Exporter v1.0.0  

