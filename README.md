# Practical Windows 11 Hacks

A collection of step-by-step Windows 11 hardware diagnostics, USB speed audits, legacy driver fixes, and practical system tweaks—documented with real-world screenshots and diagnostic tools.

---

## 📂 Guides & Hardware Audits

| Guide | Topic | Summary |
| :--- | :--- | :--- |
| [How to Audit a "Fake" USB 3.0 Hub Using USB Device Tree Viewer](./fake-usb-3-hub-audit/) | **USB & Hardware** | Step-by-step audit exposing a 7-port USB 2.0 hub disguised with blue ports (`AMECO TECHNOLOGIES`), explaining `F` / `H` / `S` speed badges, and proving companion port pairings (`Port 9` ↔ `Port 18`). |
| [Canon CanoScan LiDE 25 on Windows 11 (64-Bit) — Complete Setup & NAPS2 Guide](https://github.com/etutorialguru/canon-canoscan-lide-25-windows-11-guide) | **Legacy Drivers & Scanners** | Step-by-step guide to installing legacy Windows 7 (x64) TWAIN drivers on Windows 11, fixing the `twain_32` environment path, and restoring Canon's ScanGear CS preview/crop window via NAPS2. |

---

## 🛠️ Tools Frequently Used

* **[USB Device Tree Viewer (UsbTreeView)](https://uwe-sieber.de)** — Inspecting xHCI root hubs, companion port mappings, and negotiated USB link speeds.
* **[NAPS2 (Not Another PDF Scanner 2)](https://naps2.com)** — Free, open-source scanning utility supporting legacy TWAIN drivers, native ScanGear UI, and Tesseract OCR.

---

## 📌 How to Use This Repository

1. Click any guide title in the table above to open its dedicated folder or repository.
2. Each guide contains a complete `README.md` walkthrough along with annotated screenshots.
