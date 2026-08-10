# Mugsy (Nintendo 3DS Cuphead Runner)
Mugsy is an open-source, high-performance Nintendo 3DS homebrew runner built to play Cuphead directly on the 3DS family of systems. Inspired by Butterscotch's dual-screen UI, it pre-compiles PC game assets into 3DS-optimized binary caches for rock-solid 60 FPS gameplay and zero-stutter audio. Simply install the app on your 3DS, convert your legally owned Steam or Microsoft Store installation on PC using the included Python script, and drop the output folder onto your SD card.

# Setup & Installation Guide
## Step 1: Install Mugsy on your 3DS

**Option A: Install via Universal-Updater (Recommended)**
1. Open Universal-Updater on your 3DS.
2. Search for Mugsy in the Games section.
3. Select your preferred build target (Mugsy.cia for HOME Menu or Mugsy.3dsx for Homebrew Launcher).
4. Confirm download and install.

**Option B: Install via SD Card & FBI**
1. Download Mugsy.cia from the latest GitHub release.
2. Copy Mugsy.cia to the cias folder on your SD card.
3. Open FBI on your 3DS, navigate to SD -> cias -> Mugsy.cia.
4. Choose Install (and delete) CIA.
   
## Step 2: PC Asset Conversion
1. Download or clone this repository to your PC to access extract_assets.py.
2. Run extract_assets.py using Python 3.10+ (requires UnityPy and Pillow packages).
3. Select your local Cuphead installation folder when prompted by the script.
   
## Step 3: Copy Files to 3DS
1. Plug your 3DS SD card into your PC.
2. Copy the generated Cuphead folder into SD:/3DS/Mugsy/ (so the final path is SD:/3DS/Mugsy/Cuphead/).
3. Put the SD card back into your 3DS, launch Mugsy from your HOME Menu, and enjoy!
