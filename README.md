# GroovyMAME Converter & Cleaner (Merged Set)

A Python (`tkinter`) GUI tool built to filter, clean, and curate **MAME Merged** ROMsets alongside a selection of **CHDs**, tailored for **GroovyMAME** and **CRT** setups.

## Key Features

* **Built-in torrent client (`aria2c`):** Includes integrated torrent downloading powered by `aria2c`, complete with progress reporting (percentage, size, speed, peers, and ETA), resume support (`--continue=true`), DHT/PEX/LPD with public trackers, zero seeding (`--seed-time=0`), and cancellation support.
* **Native Merged set support:** Works directly with merged sets (`cloneof`) and resolves BIOS and device dependencies (`romof` / `<device_ref>`), writing output to `merged_filtered/` in the program root directory.
* **Curated CHD selection and copying:** Lets you point to a folder containing your chosen CHDs (subfolders or standalone `.chd` files), matches them against their parent sets/BIOS/devices, and copies accepted CHDs to the output folder. Active filters always take priority over CHD selection unless an entry is listed in the whitelist.
* **Metadata and keyword filters:**
  * **Status & System:** Non-Arcade (Consoles / PC / MESS), non-working (`preliminary`), bootlegs/pirates, prototypes/betas/tests, hacks, homebrew, and demos/promos.
  * **Gambling, Cards & Board:** Mahjong, Hanafuda, casino/gambling, slots/fruit/medal, pachinko, quiz/trivia, and board games.
  * **Display & Controls:** Vertical orientation (`90°` / `270°` / `vertical`), lightgun, trackball, spinner/paddle/dial (`dial` / `paddle`), pedals (`pedal`), and mechanical/electromechanical machines.
  * **Players, Other & Regions:** Player count filters (`1P`, `2P`, `3P+`), adult/mature, educational/print club, regions (Japan, Asia, USA/Europe), extra exclusion keywords, and a whitelist.
* **Dry-run simulation and logging:** Previews results without copying files, reports detailed counts (accepted, discarded, already existing, whitelist, and CHDs), and can export `descartados_mame.txt`.
* **Automatic DAT updates:** Fetches and streams (`iterparse`) the XML/DAT from the latest official MAME release on GitHub.
* **5-language UI:** Spanish, English, Brazilian Portuguese, Italian, and French, with automatic system language detection.

## Usage
 <img width="1135" height="1001" alt="preview" src="https://github.com/user-attachments/assets/cbdb6977-90c6-4635-bd5d-9f7c795940d3" />

1. Place `mame_conversor.py` (and optionally `aria2c.exe` and `icono.ico`) in a working folder.
2. Run the script with Python 3:
   ```bash
   python mame_conversor.py
  

