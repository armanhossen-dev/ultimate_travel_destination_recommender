# Multi-Source Time-Aware Hybrid Travel Destination Recommender

**Authors:** Md. Arman Hossen Ripon (`241-15-883`) & Abdullah Al Rafi (`241-15-212`)

## Project Files
- `ultimate_travel_destination_recommender.ipynb` — Complete Google Colab notebook (data cleaning, EDA, temporal evaluation, collaborative filtering, hybrid recommender).
- `combined_data/` — 6 required CSV datasets:
  1. `Travel details dataset.csv`
  2. `holidify.csv`
  3. `tourism_with_id.csv`
  4. `tourism_rating.csv`
  5. `user.csv`
  6. `package_tourism.csv`
- `IEEE_Presentation_Travel_Recommender.pptx` — 12-slide pure-white IEEE standard presentation.
- `IEEE_Research_Paper_Travel_Recommender.docx` & `.tex` — Two-column IEEE research paper.
- `ultimate_outputs/` — Generated `unified_destinations.csv`, `figures/`, and `tables/`.
---

[ColabFile](https://colab.research.google.com/drive/1LgulspEIVyG4ygklPgYawVRHDNO5FkdO?usp=sharing)

---

## Step-by-Step Guide: Run Online in Google Colab (For Beginners)

### Step 1: Open Google Colab
1. Go to [https://colab.research.google.com](https://colab.research.google.com) and sign in with your Google account.
2. In the pop-up window, click the **Upload** tab (or go to **File → Upload notebook** in the top menu).
3. Click **Browse** and select **`ultimate_travel_destination_recommender.ipynb`** from this folder.

### Step 2: Upload the 6 Dataset CSV Files
1. On the left sidebar of Google Colab, click the **Folder icon** (`Files`).
2. Click the **Upload to session storage** button (page with an upward arrow icon at the top of the Files panel).
3. Open the `combined_data/` folder on your computer, select **all 6 CSV files**, and click **Open**:
   - `Travel details dataset.csv`
   - `holidify.csv`
   - `tourism_with_id.csv`
   - `tourism_rating.csv`
   - `user.csv`
   - `package_tourism.csv`
4. Wait until all 6 files appear in the Files list (under `/content/`). *(Note: Colab resets session files when the runtime disconnects, so re-upload them if you start a fresh session later.)*

### Step 3: Run the Entire Notebook
1. In the top menu, click **Runtime → Run all** (or press `Ctrl+F9` / `Cmd+F9`).
2. All cells will execute in order from Cell 1 to the end:
   - Cell 1 automatically detects the 6 CSVs in `/content/`.
   - Subsequent cells clean the data, build the 545-destination catalog, run all models, display 3 charts inline, and print all evaluation tables.

### Step 4: Download Outputs from Colab (Optional)
1. After **Run all** finishes, refresh the **Files** panel on the left (click the refresh folder icon).
2. Open `ultimate_outputs/` to find `unified_destinations.csv`, `figures/` (`.png`), and `tables/` (`.csv`).
3. Hover over any file → click the **three dots (`⋮`)** → **Download**.
