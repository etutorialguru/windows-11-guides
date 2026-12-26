# How to Audit a "Fake" USB 3.0 Hub Using USB Device Tree Viewer

Many budget USB hubs advertise **"USB 3.0"** and feature **blue plastic ports**, yet secretly use USB 2.0 controller chips inside—throttling fast flash drives and external SSDs to **480 Mbit/s** instead of **5 Gbit/s**.

This guide documents a complete, step-by-step hardware audit of an **AMECO TECHNOLOGIES (SHENZHEN) CO., LTD.** 7-port USB hub using a **SanDisk USB 3.2 Gen 1 (64 GB)** pen drive. It explains how to decode USB speed badges (`F`, `H`, `S`) in Windows, why a USB 2.0 port (`Port 1`–`Port 16`) can display an `F` badge, how to prove that two different port numbers (`Port 9` and `Port 18`) belong to the **exact same physical USB socket**, and how to verify real link speeds.

---

## 🛠️ Tool & Hardware Used

* **Diagnostic Utility:** [USB Device Tree Viewer (UsbTreeView)](https://www.uwe-sieber.de/usbtreeview_e.html) by Uwe Sieber *(Free, portable Windows tool built on Microsoft's USBView)*
* **USB Hub Tested:** **AMECO TECHNOLOGIES (SHENZHEN) CO., LTD.** 7-Port USB Hub with individual power switches and blue port inserts (`Vendor ID: 0x214B`, `Product ID: 0x7260`)
* **Test Pen Drive:** **SanDisk USB 3.2 Gen 1 (64 GB)** Flash Drive (`Vendor ID: 0x0781`, `Product ID: 0x55A9`)
* **Full-Speed Reference Device:** **Lenovo 130 Wireless Mouse** (`Vendor ID: 0x17EF`, `Product ID: 0x60FF`)

### Physical Test Hardware

| 7-Port "USB 3.0" Hub (`AMECO TECHNOLOGIES`) | SanDisk USB 3.2 Gen 1 (64 GB) Pen Drive |
| :---: | :---: |
| ![7-Port USB Hub Tested](images/usbhub.jpeg) | ![SanDisk 3.2 Gen 1 Pen Drive Tested](images/pendrive.jpeg) |
| *7-port hub labeled **"3.0 USB 7 Ports HUB"** with blue plastic port inserts* | *SanDisk USB 3.2 Gen 1 (64 GB) flash drive used for speed verification* |

---

## 📖 Quick Guide: Decoding USB Port Icons (`F`, `H`, `S`) & Companion Ports

Before reading the test screenshots, two built-in indicators in **UsbTreeView** tell you everything about how a USB socket is running:

### 1. What the Letters (`F`, `H`, `S`) Next to Each Port Icon Mean
Along the left-hand device tree (highlighted by the red arrows in Step 1), every USB port icon carries a small colored letter indicating its **active negotiated bus speed**:

| Letter Badge | USB Speed Tier | Maximum Theoretical Speed | Practical Real-World File Transfer |
| :--- | :--- | :--- | :--- |
| **`F`** | **Full-Speed** (USB 1.1) | **12 Mbit/s** | ~1 MB/s *(Keyboards, mice, wireless dongles—e.g., `[Port4]` and `[Port10]`)* |
| **`H`** | **High-Speed** (USB 2.0) | **480 Mbit/s** | ~35–42 MB/s *(Legacy flash drives, throttled hubs—e.g., `[Port6]` and `[Port9]`)* |
| **`S`** | **SuperSpeed** (USB 3.0 / 3.2 Gen 1) | **5 Gbit/s** (5,000 Mbit/s) | ~400–450 MB/s *(True USB 3.x drives & SSDs—e.g., `[Port18]`)* |

### 2. Why `F` (Full-Speed) Appears on a USB 2.0 (`H`) Port (`Port 1`–`Port 16`)
On this PC's xHCI Root Hub, **`Port 1` through `Port 16`** are all USB 2.0 High-Speed (`H`) ports. However, when a low-bandwidth peripheral is plugged into one of them (such as `[Port4]` or `[Port10]`), the icon badge switches to **`F` (Full-Speed)** because the **connected device itself only supports Full-Speed (12 Mbit/s)**:

![Full-Speed Device on a High-Speed Port](images/example-full-speed-port4.png)

* **`(1)` `[Port4]` Displays an `F` Badge:** Even though `[Port4]` sits inside the `Port 1`–`Port 16` USB 2.0 block, its active badge shows **`F` (Full-Speed)**.
* **`(2)` Connected Device (`Lenovo 130 Wireless Mouse`):** A wireless mouse receiver only needs small HID polling packets rather than 480 Mbit/s bulk bandwidth.
* **`(3)` Speed Descriptor Proof:**
  ```text
  USB Version              : 1.1 (12 Mbit/s FullSpeed)
  Port maximum Speed       : High-Speed
  Device maximum Speed     : Full-Speed
  Device Connection Speed  : Full-Speed
  ```
  * **`Port maximum Speed : High-Speed`** — The PC port supports up to **480 Mbit/s**.
  * **`Device maximum Speed : Full-Speed`** — The mouse receiver only supports **12 Mbit/s** (USB 1.1).
  * **`Device Connection Speed : Full-Speed`** — USB always negotiates down to the **lowest common speed** supported by both the port and the device.

### 3. Why One Physical Socket Has Two Port Numbers (`Port 9` & `Port 18`)
Inside every physical blue USB 3.0 socket on a PC motherboard, there are **two separate sets of electrical pins**:
* **4 Front Pins (USB 2.0 Bus):** Handle `F` (Full-Speed) and `H` (High-Speed) devices—mapped to **`Port 1`–`Port 16`** on this PC (specifically **`Port 9`** for this socket).
* **5 Rear Pins (USB 3.0 SuperSpeed Bus):** Handle `S` (SuperSpeed) 5 Gbit/s devices—mapped to **`Port 17`–`Port 26`** on this PC (specifically **`Port 18`** for this socket).

Your motherboard firmware pairs these two logical ports together using the **`CompanionPortNumber`** pointer:
* **`Port 9`** points to **`CompanionPortNumber : 0x12 (Port 18)`** *(Hex `0x12` = Decimal `18`)*.
* **`Port 18`** points right back to **`CompanionPortNumber : 0x09 (Port 9)`**.

> **Key Takeaway:** Because `Port 9` and `Port 18` point to each other, they are **companion (partner) ports** wired to different pins inside the **exact same physical socket** on your PC. *(Standalone black USB 2.0 ports display `CompanionPortNumber : 0x00` because they have no SuperSpeed partner.)*

---

## 🔍 Step 1: Inspecting the AMECO USB Hub on `Port 9`

First, the **AMECO 7-Port USB Hub** (`images/usbhub.jpeg`) is plugged into the PC's physical USB 3.0 socket.

![Step 1: AMECO USB Hub on Port 9](images/step-1-ameco-hub-port9.png)

### What the Numbered Highlights Show:
* **Red Arrows (`F`, `H`, `S` Icon Badges):** Point directly to the speed indicators along the left port list—showing **`F`** (`Full-Speed`, 12 Mbit/s on `[Port4]`), **`H`** (`High-Speed`, 480 Mbit/s on `[Port6]` and `[Port9]`), and **`S`** (`SuperSpeed`, 5 Gbit/s on `[Port18]`).
1. **`(1)` Hub Enumerates on `[Port9]` with an `H` Badge:** Even though it is labeled **"3.0 USB 7 Ports HUB"** and plugged into a 5 Gbit/s PC socket, the hub connects strictly on the USB 2.0 bus (`Port 9`) as **`AMECO USB 2.0 USB Hub`**. *(Note: Because a single USB 2.0 hub controller only supports 4 ports, the manufacturer daisy-chained two 4-port USB 2.0 chips inside—shown as `[Port9]: AMECO USB 2.0 USB Hub` -> `[Port1]: AMECO USB 2.0 USB Hub`—to create 7 physical ports.)*
2. **`(2)` Companion Port Proof (`0x12` / `Port 18`):** `CompanionPortNumber : 0x12 (Port 18)` confirms that this physical socket's SuperSpeed partner is **`Port 18`** (`-> CompanionPortChain : 1-18`)—which sits completely empty.
3. **`(3)` Hardware Identity (`Vendor ID: 0x214B`):** Identifies the manufacturer as **`AMECO TECHNOLOGIES (SHENZHEN) CO., LTD.`**, while the lines directly below expose its true internal hardware: **`Product String : "USB2.0 HUB"`** and **`USB Version : 2.0 (480 Mbit/s)`**.

---

## 🧪 Step 2: Connecting the SanDisk 3.2 Pen Drive Through the AMECO Hub

Next, the **SanDisk USB 3.2 Gen 1 (64 GB)** pen drive (`images/pendrive.jpeg`) is plugged into the AMECO hub while the hub remains connected to the same PC socket.

![Step 2: SanDisk 3.2 Pen Drive Throttled Through Hub](images/step-2-sandisk-on-hub.png)

### What the Numbered Highlights Show:
1. **`(1)` Trapped Under `[Port9]` (`Port Chain: 1-9-3`):** Instead of using the SuperSpeed bus, the **`USB SanDisk 3.2Gen1 SCSI Disk Device`** appears under `[Port9]` -> `[Port3]` with an **`H` (High-Speed)** badge.
2. **`(2)` Pen Drive Identity (`Vendor ID: 0x0781`):** Confirms the device is an authentic **`Sandisk Technologies, Inc.`** **`SanDisk 3.2Gen1`** drive (`Product ID: 0x55A9`).
3. **`(3)` The Bottleneck Exposed (Speed Descriptor Block):**
   ```text
   Port maximum Speed       : High-Speed
   Device maximum Speed     : SuperSpeed
   Device Connection Speed  : High-Speed
   ```
   * **`Port maximum Speed : High-Speed`** — The AMECO hub port is capped at **480 Mbit/s**.
   * **`Device maximum Speed : SuperSpeed`** — The SanDisk pen drive itself supports **5 Gbit/s**.
   * **`Device Connection Speed : High-Speed`** — Because the hub port lacks SuperSpeed lanes, the drive is forced down to **480 Mbit/s** (`USB Version: 2.1 (USB 3.0 connected at HighSpeed)`), capping real-world file transfers to **~35–42 MB/s**.

---

## ⚡ Step 3: Connecting the SanDisk 3.2 Pen Drive Directly to the Same PC Socket

Finally, the AMECO hub is unplugged, and the **exact same SanDisk 3.2 Gen 1 pen drive** (`images/pendrive.jpeg`) is plugged directly into that **exact same physical PC socket**.

![Step 3: SanDisk 3.2 Pen Drive Running Directly on Port 18](images/step-3-sandisk-direct-port18.png)

### What the Highlighted Boxes Show:
* **Left Tree (`[Port18]` with `S` Badge):** With the fake hub removed, the PC detects the SanDisk drive's 5 rear SuperSpeed pins and routes it straight to **`[Port18]`** (`Port Chain: 1-18`) with an **`S` (SuperSpeed)** badge—leaving `[Port9]` completely empty.
* **Top Right (`CompanionPortNumber : 0x09 (Port 9)`):** `Port 18` reports **`CompanionPortNumber : 0x09 (Port 9)`** (`-> CompanionPortChain : 1-9`), proving 100% that **`Port 18`** and **`Port 9`** are the exact same physical socket on the PC.
* **Summary Block (`USB Version : 3.2 Gen 1 (aka USB 3.0 - 5 Gbit/s)`):**
  ```text
  USB Version              : 3.2 Gen 1 (aka USB 3.0 - 5 Gbit/s)
  Port maximum Speed       : SuperSpeed
  Device maximum Speed     : SuperSpeed
  Device Connection Speed  : SuperSpeed
  ```
  True **5 Gbit/s SuperSpeed** is unlocked, along with **`896 mA`** power allocation and all **`5`** UASP endpoints active.

---

## 📊 Side-by-Side Comparison Summary

| Metric | Wireless Mouse on `Port 4` | SanDisk 3.2 via AMECO Hub (Step 2) | SanDisk 3.2 Direct in PC Socket (Step 3) |
| :--- | :--- | :--- | :--- |
| **Active Root Port & Badge** | **`Port 4`** (`F` — Full-Speed) | **`Port 9`** (`H` — High-Speed) | **`Port 18`** (`S` — SuperSpeed) |
| **Companion Port Pointer** | `0x00` (USB 2.0-only port) | `0x12 (Port 18)` | `0x09 (Port 9)` |
| **Negotiated USB Version** | `1.1 (12 Mbit/s FullSpeed)` | `2.1 (USB 3.0 connected at HighSpeed)` | **`3.2 Gen 1 (aka USB 3.0 - 5 Gbit/s)`** |
| **Port Maximum Speed** | `High-Speed` (480 Mbit/s) | `High-Speed` (480 Mbit/s) | **`SuperSpeed` (5,000 Mbit/s)** |
| **Device Maximum Speed** | `Full-Speed` (12 Mbit/s) | `SuperSpeed` (5,000 Mbit/s) | **`SuperSpeed` (5,000 Mbit/s)** |
| **Device Connection Speed** | **`Full-Speed` (12 Mbit/s)** | **`High-Speed` (480 Mbit/s)** | **`SuperSpeed` (5,000 Mbit/s)** |
| **Real-World Throughput** | ~1 MB/s | ~35–42 MB/s | **~400–450 MB/s** |

---

## ✅ How to Verify Any USB 3.0 Hub Before Keeping It

1. Open **UsbTreeView** and plug the hub into a known blue USB 3.0 port on your PC.
2. Check if the hub creates a **`Generic SuperSpeed USB Hub`** entry on its **SuperSpeed companion port** with an **`S`** badge *(for example, on this PC, `Port 1`–`Port 16` handle USB 2.0 while `Port 17`–`Port 26` handle SuperSpeed—exact port numbers vary by motherboard)*.
3. If it only appears on the USB 2.0 port (`H` badge) while its **`CompanionPortNumber`** sits idle, the hub is **not a true USB 3.0 hub**.
