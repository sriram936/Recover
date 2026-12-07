# Digital Forensics Lab: File Recovery, Carving & GUI Investigation

A portable, hands-on digital forensics lab built around a pre-configured Docker container (`ghcr.io/sriram936/forensics-cli:latest`) and realistic FAT32 disk images. Students investigate a simulated suspect storage drive across three industry-standard forensic workflows:

1. **The Sleuth Kit (TSK):** Metadata-driven deleted file recovery (`fls` & `icat`) and demonstrating why metadata recovery fails after a disk format.
2. **Scalpel:** Signature-based raw file carving (`scalpel`) on a formatted drive—including custom header rules and recovering disguised files (`innocent_cat.jpg` containing a PDF).
3. **Autopsy:** Full graphical forensic investigation, including unallocated space analysis, extension mismatch detection, keyword search, nested Virtual Machine (`suspect_vm.vhd`) extraction, and HTML report generation.

---

## 📦 Evidence Overview (Included Inside the Container)

| Disk Image | Description | Forensic Scenario |
| :--- | :--- | :--- |
| **`case_disk.dd`** (50 MB) | FAT32 drive where files were deleted (`rm`) | Filesystem metadata entries still exist in unallocated directory tables. |
| **`formatted_disk.dd`** (50 MB) | Cloned drive that was quick-formatted (`mkfs.vfat`) | Filesystem metadata is wiped; raw file bytes remain in unallocated clusters. |

**Planted Artifacts (Hidden Across Both Images):**
- `passwords.txt` — Contains `PROJECT_KEY=MASTER-9921`
- `evidence_photo.jpeg` — Sample JPEG photograph
- `financial_report.pdf` — Standard PDF document
- `innocent_cat.jpg` — A PDF document renamed with a `.jpg` extension (tests extension mismatch & magic-byte carving)
- `suspect_vm.vhd` — A nested 10 MB Virtual Hard Disk containing a deleted file (`vm_secret.txt` with `VM_SECRET_CODE=ALPHA-777`)

---

## 🛠️ Prerequisites & Downloads (Windows, Linux & macOS)

To complete both the CLI and GUI portions of this lab, install **Docker** and **Autopsy** for your operating system:

### 1. Windows (10 / 11)
- **Docker Desktop for Windows:** [Download here](https://www.docker.com/products/docker-desktop/) (requires WSL 2 enabled; launch Docker Desktop before running commands).
- **Autopsy (GUI):** [Download the Windows `.msi` installer](https://www.autopsy.com/download/) (bundles Java and The Sleuth Kit automatically).

### 2. Linux (Ubuntu / Debian / Arch / Fedora)
- **Docker Engine:**
  - **Ubuntu/Debian:** `sudo apt update && sudo apt install -y docker.io && sudo systemctl enable --now docker`
  - **Arch / Archcraft:** `sudo pacman -S docker && sudo systemctl enable --now docker`
  - *(Optional)* Run Docker without `sudo`: `sudo usermod -aG docker $USER && newgrp docker`
- **Autopsy (GUI):**
  - **Via Snap (Recommended — bundles Java 17 & dependencies):** `sudo snap install autopsy`
  - **Manual `.deb` / `.zip`:** [Download from Autopsy.com](https://www.autopsy.com/download/) (requires OpenJDK 17 and `sleuthkit-java`).

### 3. macOS (Apple Silicon & Intel)
- **Docker Desktop for Mac:** [Download here](https://www.docker.com/products/docker-desktop/) (choose Apple Silicon or Intel chip; open Docker Desktop so the daemon is running).
- **Autopsy (GUI):** [Download the macOS `.dmg` installer](https://www.autopsy.com/download/) (if macOS Gatekeeper blocks opening, right-click the app in **Applications → Open**).

---

## 🚀 Part 1: Launch the Forensics CLI Container

Pull and start an interactive shell inside the pre-built forensics container (no login required):

```bash
docker run -it --rm ghcr.io/sriram936/forensics-cli:latest
```

You will land directly in `/evidence` containing `case_disk.dd` and `formatted_disk.dd`.

---

## 🔍 Part 2: CLI Lab — The Sleuth Kit (Metadata Recovery)

### Step 1: List Deleted Files on `case_disk.dd`

Use `fls` to inspect filesystem metadata for deleted entries (`*` indicates deleted files):

```bash
fls -r -p case_disk.dd
```

### Step 2: Recover `passwords.txt` by Inode Number

Note the inode number displayed next to `passwords.txt` (e.g., `5`), then extract its raw data blocks using `icat`:

```bash
icat case_disk.dd 5 > recovered_passwords.txt
cat recovered_passwords.txt
```

*Expected output:* `PROJECT_KEY=MASTER-9921`

### Step 3: Observe Metadata Failure on a Formatted Drive

Run `fls` on `formatted_disk.dd`:

```bash
fls -r -p formatted_disk.dd
```

*Result:* Returns nothing. Formatting overwrote the File Allocation Table and root directory entries, making metadata-based tools blind to the remaining data.

---

## 🧩 Part 3: CLI Lab — Scalpel (Signature-Based File Carving)

Scalpel bypasses filesystem metadata completely by scanning raw disk blocks for file headers and footers (plus a custom `PROJECT_KEY=` rule pre-configured in `/etc/scalpel/scalpel.conf`).

### Step 1: Carve Files from `formatted_disk.dd`

```bash
scalpel formatted_disk.dd -o carved_out/
```

### Step 2: Inspect the Carved Artifacts

```bash
ls -R carved_out/
cat carved_out/txt-*/*.txt
```

- **Findings:**
  - `jpg-1-0/` — Recovered `evidence_photo.jpeg`
  - `pdf-3-0/` — Recovered **two** PDFs (`financial_report.pdf` and the disguised `innocent_cat.jpg`, proving Scalpel identifies true `%PDF` magic bytes regardless of file extension)
  - `txt-4-0/` — Recovered `PROJECT_KEY=MASTER-9921` via custom keyword header carving

Type `exit` when finished to close the container.

---

## 🖥️ Part 4: GUI Lab — Autopsy Investigation

### Step 1: Export the `.dd` Disk Images to Your Host Machine

Run the appropriate command in a local terminal to copy the disk images out of the container into a local `evidence/` folder:

- **Linux / macOS (Bash / Zsh):**
  ```bash
  mkdir -p evidence && docker run --rm -v "$(pwd)/evidence:/out" ghcr.io/sriram936/forensics-cli:latest cp -r /evidence/. /out/
  ```
- **Windows (PowerShell):**
  ```powershell
  mkdir evidence; docker run --rm -v "${PWD}/evidence:/out" ghcr.io/sriram936/forensics-cli:latest cp -r /evidence/. /out/
  ```

### Step 2: Create a Case & Ingest `case_disk.dd`

1. Open **Autopsy** and click **New Case** → Enter a case name (e.g., `Forensics_Lab`) → **Next → Finish**.
2. **Select Data Source:** Choose **Disk Image or VM File** → Browse to your local `evidence/case_disk.dd`.
   - *Note (Linux Snap users):* Change the file picker dropdown from default image types to **All Files** so `.dd` files are visible.
3. **Configure Ingest Modules:** Set the top dropdown to **All Files, Directories, and Unallocated Space**, and ensure these modules are checked:
   - **File Type Identification**
   - **Extension Mismatch Detector**
   - **Picture Analyzer**
   - **Keyword Search**
   - **Interesting Files Identifier**
   - **PhotoRec Carver**
   - **Virtual Machine Extractor**
4. Click **Next → Finish** and wait for the analysis progress bar in the bottom-right corner to reach `100%`.

### Step 3: Analyze Findings in Autopsy

Navigate the left-hand tree to verify all forensic artifacts:

- **Deleted Files (`Views → Deleted Files`):** View all 5 deleted files (`passwords.txt`, `evidence_photo.jpeg`, `financial_report.pdf`, `innocent_cat.jpg`, `suspect_vm.vhd`) with original timestamps and file contents.
- **Extension Mismatch (`Results → Extension Mismatch Detected`):** Verify `innocent_cat.jpg` is flagged because its MIME type (`application/pdf`) contradicts its `.jpg` extension.
- **Nested Virtual Machine (`Data Sources → suspect_vm.vhd`):** Expand the automatically extracted virtual disk and inspect its **Deleted Files** view to find `vm_secret.txt` (`VM_SECRET_CODE=ALPHA-777`).
- **Keyword Search (`Tools → Keyword Search` or `Ctrl + Shift + K`):** Search for `MASTER-9921` and `ALPHA-777` to locate exact hits across both the physical disk and nested VM.
- **Generate Report (`Generate Report` on the top toolbar):** Select **HTML Report** to export a complete forensic case report.
