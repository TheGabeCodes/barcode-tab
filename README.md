# Barcode Tab

**[Open Barcode Tab →](https://thegabecodes.github.io/barcode-tab/)** (works best on your phone)

**Put it on my tab.**

Sometimes you just need a handful of barcodes: to bulk-import a collection, look things up later, or take stock of what you have. Not worth installing an app, definitely not worth buying a scanner. Open this tab, scan with your phone's camera, and copy the list when you're done. Nothing gets uploaded; your tab stays in your browser.

## What it's good for

- **Cataloging a collection.** Discs for blu-ray.com, records, games, or books by ISBN for catalog sites that take a pasted list.
- **Research and price checks.** Grab codes in a store, look them up at home.
- **Moving or insurance inventory.** A list of what's in a box or a room.
- **Pantry or shelf counts.** See what you have before you shop.
- **Small stocktakes.** A craft-fair table, a club's equipment closet, a classroom library.
- **Returns and warranties.** Save the product codes before the boxes go out.
- **Telling editions apart.** A standard release and a steelbook share a title but not a barcode.

## How to use it

1. Open the page on your phone and tap **Start camera**. Safari will ask for camera access.
2. Point at a barcode, about 6–8 inches away. When the page recognizes one, it outlines it in green and shows the number. In a dim room, tap **Light**.
3. Tap **Capture** to put it on your tab. Clean reads go straight on, with an Undo, and the camera view flashes green with a big ✓ and the running count (#47). A code with a bad check digit asks you first.

**Not sure you scanned the one in your hand? Just scan it again.** In List, Movies and Books modes a repeat is harmless. You get a different signal: two lower beeps, a gold ↺ on the camera view, and a gold "Already on your tab · added 2:14 AM" banner, and nothing is added twice. (In Count mode, a rescan adds one to the count instead.)
4. When you're done, **Copy**, **Share**, or download a **CSV**.

Other ways in:
- **Photo** opens the iPhone camera or photo picker and reads a still image. It's good for small or shiny barcodes, and one photo can hold several items. The photo comes back with a numbered outline on every barcode it read, so a barcode without an outline is one it missed. Retake that one closer, or scan it on its own. **Add all N found** adds the clean ones in one tap.
- **Type a code** for anything that won't scan.

Tap a code to fix a misread. The **⋯** button next to it has look-up links and Remove.

## Snapshots: which case was that?

Every code you add keeps two pictures from that moment: a sharp close-up of the barcode and a wider view of what the camera saw (for a photo, the whole photo). If a code on your tab looks wrong, tap its snapshot: compare the printed digits in the close-up with the code, and use the wider view to see which case it came from. Then pull that case and rescan it.

- While the camera is on, **Just added** under the camera shows the last few, numbered to match your tab.
- Each item on your tab shows its close-up. Tap it to see both pictures bigger.
- Rescanning a code that's already on your tab keeps the first snapshot. Codes you type in have none.
- **⚠ Unusual code.** North American products almost always have 12-digit UPCs. A 13-digit code (other than a book's ISBN) is either a real import or a misread, so it's only added once its snapshot confirms it, and it gets a gold "Unusual code" mark on your tab. Tap its picture and compare the printed digits.
- Snapshots stay on your phone with your tab. They aren't included in Copy, Share or CSV.

## Modes

Pick a mode from the menu at the top. You can also link straight to one, e.g. `?mode=movies`.

| Mode | What changes |
|---|---|
| **List** | The default. Scan, then copy or export. |
| **Movies** | Copy gives one UPC per line, ready for blu-ray.com's importer. See [Importing into blu-ray.com](#importing-into-blu-raycom). |
| **Books** | Expects ISBNs (978/979…), flags anything else, and adds an Open Library look-up link. |
| **Count** | Scanning a code again adds one instead of flagging a duplicate. Each item has − and + buttons. Copy gives `code,count`; the CSV has a quantity column. |

## Importing into blu-ray.com

blu-ray.com has a bulk importer that takes a pasted list of UPCs, but it's easy to miss.

1. In Movies mode, tap **Copy** (or Share it to your computer).
2. On blu-ray.com, signed in, open your collection page and find the **Import** link. It sits among a lot of other links.
3. Paste the codes into the UPCs/EANs box and continue to the preview. 4K and Blu-ray codes can go in together.
4. Check the preview before you click **Finalize**:
   - **Duplicates:** different editions sometimes share a UPC, so you can get an extra match to remove.
   - **"Category to import to":** this means ownership (e.g. *Owned*), not disc format.
   - **"Import as watched":** it may be checked by default. Uncheck it if you haven't watched them.

**For big batches, the preview is your check.** It shows the cover for every code before anything is saved, so scroll through it: a missing or unexpected cover stands out much faster than a list of numbers.

After importing, every disc appears under its exact release. blu-ray.com's **Blu-ray** tab shows your whole disc collection, 4K included, and the **4K** tab shows just the 4K releases. That's how the site always displays collections, not something the import does. To see only 1080p Blu-rays, use **Search collection** and set the video resolution to 1080p.

## Exporting

- **Copy:** one code per line (`code,count` in Count mode).
- **Share:** opens the phone's share sheet (Messages, Notes, Mail…). It only appears where the browser supports sharing.
- **CSV:** columns `code, type, quantity, scanned_at`. On iPhone it saves to the Files app.

A **"not exported yet"** counter shows anything you haven't copied, shared or downloaded. Phones don't let a web page warn you when you close it, so this counter is the warning. Desktop browsers do get a "leave this page?" prompt when anything is unexported.

## Look-up links

Each code has links that open in a new tab:
- **Search the web**, a DuckDuckGo search for the code. It's DuckDuckGo, not Google, because on iPhone google.com links open the Google app if it's installed.
- **Open Library**, for ISBNs.

Nothing is sent anywhere until you tap a link.

## Keep it on your Home Screen

In Safari, tap **Share → Add to Home Screen**. You get an app icon and a full-screen view. It also matters for your data: Safari can clear a site's saved data after about a week of not visiting it in a regular tab, while Home Screen web apps keep theirs.

After the first visit, the page and the barcode reader are cached on the phone, so it keeps working with poor or no signal.

## Running tab (experimental)

A checkout mode. Turn on **Running tab** in the settings at the bottom, and each barcode goes on your tab once it reads cleanly twice in a row, with no tap. It works like a grocery-store scanner: slide, beep, next. It's handy with the phone propped up or on a stand. A small gold badge with circular arrows shows in the bottom-left corner of the camera view while it's on.

- **Two reads to be sure.** A code is added once it reads the same twice in a row with a valid check digit, which takes a split second. A rare misread can still pass the check digit, but it almost never repeats exactly, so this keeps bad codes off your tab. The same rule applies to the green outline and **Capture**. If a barcode flashing past the camera ever gets added by mistake, tap **Undo**.
- **Checked against its picture.** Before a new code goes on your tab, the app reads the close-up snapshot of that moment again with a slower, more careful reader. If the snapshot shows a different code, the live read was wrong and nothing is added; keep the case in view and the real code will go on. If the snapshot is too blurry to read, it tries the next moments for up to a second. This applies to **Capture** too.
- **No repeat adds.** A barcode that stays in view isn't added again until it has left the camera for about a second, so a case left sitting there doesn't keep adding itself, even in Count mode.
- **Works by ear.** One beep means added; two lower beeps mean it's already on your tab.
- **Screen stays on.** The page asks the browser to keep the screen awake while the running tab is scanning. The diagnostic line shows whether that request was granted.

## Camera controls

These appear only when your phone's browser offers them:
- **Light:** the flash, as a steady light.
- **Zoom** (1× / 2× / 3×, top-left of the camera view): step back to where the lens can focus, and the barcode still fills the box.
- **Camera** (in the settings at the bottom): pick a different back lens if Safari lists more than one.

The small grey line under the buttons is a diagnostic readout: which camera the page got, its resolution, what it supports, and how fast each check runs. It's there while scanning is being tuned.

## Settings

The settings are at the bottom of the page and are remembered:
- **Appearance:** Auto follows your phone's dark/light setting; Dark and Light override it.
- **Barcode types:** Product codes (UPC/EAN, the default) or All types (QR, Code 128 and so on).
- **Scan speed:** how often the camera view is checked for a barcode. Battery saver (5 a second), Balanced (15, the default) or Fast (30, quickest to catch a steady moment, but the phone may get warm). The camera itself uses power whenever it's on, at any speed.
- **Camera resolution:** High (4K, the default) or Standard (1080p). High reads barcodes from farther away. Standard uses less battery and runs cooler, so you may need to hold cases closer or use 2× zoom. Higher resolution and faster scan speeds both use more battery and can warm the phone.
- **Running tab (experimental):** off by default. See above.
- **Beep on scan:** on by default. One high beep when a code is added, two lower beeps when it's already on your tab. On iPhone it follows the ring/silent switch, so you won't hear it when your phone is on silent.

## How codes are cleaned up

- The barcode reader reports US 12-digit UPC-A codes as 13-digit EAN-13 codes with a leading `0`. The leading `0` is removed, so the code matches the 12 digits printed on the box.
- Short 8-digit UPC-E codes are expanded to their 12-digit UPC-A form.
- Product codes are checked against their check digit. A failed check is flagged in red, which usually means a misread.

## Privacy

Your tab, its snapshots and your settings are stored only in this browser. The page makes no network requests except to load its own files. Look-up links open other sites only when you tap them.

## Ideas for later

- **Multiple tabs:** separate lists side by side, each with its own mode.
- **Product look-ups via API:** fill in titles automatically. This needs a service that allows calls from a web page and a clear opt-in, since codes would leave the device.
- **Look-up sites per tab or mode:** for example, a site-specific search (such as blu-ray.com) for a movies tab, without building one site into the app.

## Credits

Barcode reading uses [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) (MIT), built on [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) (Apache 2.0). Both are included in `vendor/zxing/` with their license files.

## License

No license has been chosen yet.
