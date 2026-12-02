# ComfyUI_ImageIndexer
A python app that will index your ComfyUI created images and their metadata and store them in a Sql Lite Db. It includes and indexer, an image browser and a full screen slide show. Thank you Claude!

Simple to install and use. Immensely useful if you have thousands of images that you created in ComfyUI that you need to be able to search and view.

This is a Windows application!

# ComfyUI Image Indexer and Image Browser

There are two parts, and both live in **`D:\ImageIndexer`**:
1. **The indexer** (`indexer.py`) scans your ComfyUI PNGs. It reads the generation data embedded in each file (models, LoRAs, seed, sampler, prompts and more), makes a thumbnail, and stores everything in `comfyui_images.db`.
2. **The image browser** (`app.py`) is a local web app for searching that database. It runs on your PC only.

## Files (copy all of them into D:\ImageIndexer, keeping the folders)
```
D:\ImageIndexer\
  indexer.py           the indexer
  schema.sql           the database layout (used by the indexer)
  app.py               the web app
  templates\index.html the search page
  templates\detail.html the page for one image
  static\app.js        the search page's code
  static\common.js     favorite stars and delete (used by both pages)
  static\slideshow.js  the full-screen slide show
  static\style.css     the look
  requirements.txt     the Python packages needed
  run_indexer.bat      double-click to index a folder
  start_webapp.bat     double-click to start the browser
  comfyui_images.db    the database (created on the first indexer run)
```

## One-time setup
1. Install Python 3.10 or newer from https://www.python.org/downloads/. In the installer, tick **"Add python.exe to PATH"**.
2. Open **Command Prompt** and run:
   ```
   cd /d D:\ImageIndexer
   pip install -r requirements.txt
   ```
   This installs Flask (the web server), Pillow (for thumbnails) and Send2Trash (so deleted images go to the Recycle Bin).

## Step 1: Index your images
Double-click **`run_indexer.bat`** and enter your image folder when it asks. Or run it from Command Prompt:
```
cd /d D:\ImageIndexer
python indexer.py "D:\ComfyUI\output"
```
Subfolders are included. When the run finishes, you'll see a summary like this:
```
Found 12840 PNG files, 12840 new or changed. Database: D:\ImageIndexer\comfyui_images.db
Done in 410.2s. Added 12801, updated 0, skipped duplicates 37, errors 2, without ComfyUI metadata 0. Images in database: 12801.
```
**After new renders**, run it again. Only new or changed files are processed, so later runs are quick. Images that were moved or renamed keep their `image_id`. Every run is logged, and the web app shows when the last one happened.

### Indexer options
| Option | What it does |
|---|---|
| `--db D:\path\images.db` | Use a different database file. The default is `comfyui_images.db` next to the script |
| `--no-recursive` | Scan only the top folder and skip subfolders |
| `--thumb-size 384` | Thumbnail size in pixels (the default is 256). `0` turns thumbnails off |
| `--workers 12` | How many images to process at once. The default is your CPU cores minus one |
| `--full` | Re-index every file, even unchanged ones. Use this after updating the indexer |
| `--prune` | Remove database entries for images you deleted from the folder |

You can index several folders into the same database by running the indexer once for each folder.

## Step 2: Browse and search
Double-click **`start_webapp.bat`**, or run it from Command Prompt:
```
cd /d D:\ImageIndexer
python app.py
```
Your browser opens at **http://127.0.0.1:5000**. Keep the black window open while you use the browser, and close it (or press Ctrl+C) to stop the web app.

**What's on the page**
- **Top of the page:** the total number of images in the database, and the date and time the indexer last ran, with that run's counts and folder.
- **Search panel:** positive prompt text (`cat*` matches words that start with "cat"), model, aspect ratio, minimum width and height, created date range (from and to), and file or folder name. The LoRA list sits on the right and shows 8 at a time. Ctrl+click to pick several, and the image must use all of them.
- **Results:** each row shows the thumbnail, the file name and folder, created date, resolution, size, model, LoRAs (with strengths) and a favorite star.
  - **Sorting:** click any column heading to sort by it, and click again to reverse the order. Sorting by Favorite puts starred images first.
  - **Paging:** First, Prev, Next and Last buttons, a box to jump to a page, and 25, 50, 100 or 200 results per page.
  - **Open image ↗** (or clicking the thumbnail) opens the full-size image in a new tab. **Details** (or clicking the file name) shows everything stored for that image.
- **Favorites:** click the star to mark an image as a favorite (it turns red), and click it again to undo. This is saved in the database right away, in the `favorite` column. Tick **Favorites only** in the search panel to show only starred images. The Details page has the same star.
- **Delete:** the trash can icon next to the star (or the Delete image button on the Details page) asks you to confirm first. It then moves the image file to the Windows **Recycle Bin**, so you can restore it from there if needed, and removes the image from the database. If you restore a file from the Recycle Bin, run the indexer again to add it back (its favorite star will not come back).
- **Previous / Next:** the top of the Details page has Previous and Next buttons that step through the results in the same order and with the same filters as the list you came from. It also shows "Image 25 of 2,658". The ← and → arrow keys do the same. Back to results returns to the page of the list that holds the current image. After you delete an image from the Details page, it moves on to the next image.
- **Slide show:** the **▶ Slide show** button next to the result count shows the current results full screen, in the same filter and sort order, starting from the first one.
  - **Next image:** click the mouse, or press → / ↓ / Space.
  - **Previous image:** press ← / ↑, or right-click.
  - **First / last image:** press Home / End.
  - **Favorite:** press **F** to star or unstar the current image.
  - **Info bar:** moving the mouse shows the file name and position (such as "12 of 340") for a moment. Press **I** to keep it on screen.
  - **Exit:** press **Esc** to return to the search page as you left it.
  - **Looping:** after the last image, the slide show starts again from the first.
- Your searches are kept in the page address, so you can bookmark a search and use the browser's Back button.

### Web app options
| Option | What it does |
|---|---|
| `--port 8000` | Use another port if 5000 is busy |
| `--db D:\path\images.db` | Use a different database |
| `--no-browser` | Don't open the browser automatically |

The web app only changes the database to save favorites and remove deleted images. It only listens on `127.0.0.1`, so other computers on your network can't reach it. You can run the indexer while the web app is open. Refresh the page to see the new images.

## What gets stored
- **images**: one row per image, with an `image_id` identity key and a `favorite` flag (0 or 1). Each row holds the file path, size, resolution, aspect ratio, date (the file's modified time), models (UNet or checkpoint, CLIP, VAE), seed, steps, CFG, sampler, scheduler, denoise, batch size, the prompts, the save prefix, a LoRA summary, the workflow ID, the ComfyUI version, custom node packages, a WebP thumbnail, and the raw `prompt` and `workflow` JSON.
- **image_loras**: the **enabled** LoRAs only, with their model and clip strengths.
- **image_samplers**: one row per sampler pass (main pass, hires fix, refiner).
- **node_inputs**: every setting from every node, including custom nodes.
- **prompts_fts**: a full-text search index of the prompts.
- **indexer_runs**: one row per indexer run (the time, the folder, and the counts).
- **skipped_files**: duplicates and unreadable files, so rescans skip them.

## Notes and limits
- Only PNG files are read, because that is the format in which ComfyUI's SaveImage embeds the workflow.
- The model, seed and prompt are found by tracing the graph back from the SaveImage node. This works for the standard samplers (KSampler, KSamplerAdvanced, SamplerCustom/Advanced). Unusual custom samplers may leave some columns empty, but their values are still on the Details page under "All node settings".
- The created date is the file's modified time. Copying files with Windows Explorer keeps it.
- You can copy the database file to back it up while neither app is running.

