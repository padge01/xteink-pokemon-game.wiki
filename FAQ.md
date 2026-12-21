# FAQ & Troubleshooting

### Will this erase my books, fonts, or reading progress?
No. Flashing firmware does not touch the SD card. Merge `pokemon/` onto the root without formatting or deleting existing folders.

### Does leaving a book open count?
No. Active reading requires real page turns in EPUB, TXT, or XTC books.

### Can I get all 151 solo?
Yes. Missing starters are gifted like Pokémon Yellow, trade evolutions use Link Cables found while reading, and all 5 Legendaries are catchable in-game.

### Which Home dashboards show the Pokémon bar?
Dashboard, Lyra, Lyra 3 Covers, and RoundedRaff. Other themes still work normally and Pokémon is always in the menu.

### Can I go back to stock CrossInk?
Yes. Flash standard CrossInk via **Settings → System → SD Card Firmware Update**. Saves stay in `/.crosspoint/`.

### What about X4 Classic, X4 Pro, or Sticky?
Not supported yet. X3 and X4 share one ESP32-C3 binary; X4 Classic, X4 Pro, and Sticky use ESP32-S3 (and touch on Pro/Sticky).

### "Copy /pokemon to SD card." error
Make sure you extracted the ZIP (do not copy the `.zip` itself) and `/pokemon/ui/font.bmp` exists directly at the SD root (not `/pokemon/pokemon/`).

### X3 won't show up over USB-C
The X3 flashes over **microSD card**, not USB-C. On CrossInk, copy `firmware-x3-x4.bin` to the SD root and use **Settings → System → SD Card Firmware Update**. On stock X3 firmware, install CrossInk once via [Inky Flash Tools](https://inky.crossink.dev/#flash-tools) using **I have a locked device** first.
