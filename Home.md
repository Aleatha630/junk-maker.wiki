# Junk Maker Documentation & Wiki 📖

Welcome to the Junk Maker wiki! Here is a breakdown of what happens under the hood when you run the generator.

---

## 🧪 Generated Artifact Types

Junk Maker doesn't just create empty 0-byte text files. It generates semi-valid structures for various file types:

* **DOOM WADs (`.wad`):** Packs binary header signatures (`IWAD`/`PWAD`), lump entry counts, and directory offset tables.
* **PNG Images (`.png`):** Generates valid $16 \times 16$ single-color PNG byte streams complete with `IHDR`, `IDAT`, and `IEND` chunks.
* **SQLite Databases (`.db`, `.sqlite`):** Writes valid 16-byte SQLite v3 header markers and page structures.
* **TrueType Fonts (`.ttf`):** Builds dummy offset sub-tables containing `cmap`, `head`, `hhea`, and `maxp` tags.
* **Source Code (`.py`, `.c`, `.js`, `.html`):** Populates files with syntax-valid code snippets, imports, and boilerplates.
* **Config Files (`.json`, `.yaml`, `.ini`):** Creates structured key-value pairs (with occasional intentional JSON malformations for parser testing).

---

## 🌲 Directory Structure & Naming Mechanics

The directory generator uses eight distinct naming algorithms:
1. **System Seeds:** Picks names like `SysWOW64`, `node_modules`, `AppData`, or `vendor`.
2. **Hex Suffixes:** Generates names like `build_engine_4a8f1c`.
3. **UUID Strings:** Formats 36-character hyphenated GUID structures.
4. **Timestamps:** Appends millisecond Unix timestamps to randomized words.
5. **Dot Folders:** Prepend `.` to foldernames to simulate hidden unix directories.

---

## 🛠️ Frequently Asked Questions (FAQ)

**Q: Will this break my computer?**
**A:** No. Everything is strictly contained inside a folder named `useless_generated_folder` created directly on your Desktop.

**Q: How do I open the app?**
**A:** Just double-click `junk maker.py`.

**Q: How do I clean up the generated files?**
**A:** Just drag the `useless_generated_folder` on your Desktop into the Recycle Bin / Trash.