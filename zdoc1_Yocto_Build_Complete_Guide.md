# RZ/V2H Yocto Build — Complete Step-by-Step Guide

## Overview

This document describes every command in the Yocto build process, what each command does to the filesystem, which steps use local files vs fetch from online, and where all outputs go.

**Source:** https://renesas-rz.github.io/rzv_ai_sdk/7.10/howto_build_aisdk_v2h.html

**Prerequisites:**
- Host: Ubuntu 22.04 LTS (64-bit)
- Disk: ~200GB free
- RAM: 16GB+ recommended
- `${WORK}` must be set (e.g., `export WORK=~/ai_sdk_work`)

---

## Directory Structure Before Build

```
${WORK}/
└── src_setup/
    └── (your downloaded files go here)
        ├── RTK0EF0180F06000SJ_linux-src.zip     ← Downloaded from Renesas
        ├── 0001-system-setting-for-RZV2H-AI_SDK-v6.00.patch  ← Optional
        ├── e-CAM22_CURZ*.patch                  ← Optional (e-con camera)
        ├── 0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch  ← Optional
        ├── 0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch      ← Optional
        └── 0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch    ← Optional
```

---

## Step 1: Verify Environment Variable

### Command
```bash
printenv WORK
```

### Effect
- **Input:** None
- **Output:** Prints the path to your working directory (e.g., `/home/user/ai_sdk_work`)
- **Files changed:** None
- **Purpose:** Verify `${WORK}` is set correctly

---

## Step 2: Extract RZ/V2H AI SDK Source Code

### Command 2.1: Create working directory
```bash
mkdir -p ${WORK}/src_setup
```

### Effect
- **Input:** None
- **Output:** Creates directory `${WORK}/src_setup/`
- **Files created:** `${WORK}/src_setup/` (empty directory)
- **Online fetch:** ❌ No

### Command 2.2: Move to working directory
```bash
cd ${WORK}/src_setup
```

### Command 2.3: Extract zip file
```bash
unzip <Path>/RTK0EF0180F*_linux-src.zip -d ${WORK}/src_setup
```

### Effect
- **Input:** `RTK0EF0180F06000SJ_linux-src.zip` (downloaded from Renesas)
- **Output:** Extracts 3 files
- **Files created:**
  ```
  ${WORK}/src_setup/
  ├── README.txt
  ├── rzv2h_ai-sdk_yocto_recipe_v6.00.tar.gz
  └── oss_pkg_rzv_v6.00.7z
  ```
- **Online fetch:** ❌ No (local extraction)

### Command 2.4: Verify contents
```bash
ls -1 ${WORK}/src_setup
```

---

## Step 3: Build RZ/V2H AI SDK Source Code

### Command 3.1: Install necessary software
```bash
sudo apt-get update
sudo apt install build-essential chrpath cpio debianutils diffstat file \
gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo \
unzip wget xz-utils zstd bmap-tools
```

### Effect
- **Input:** None
- **Output:** Installs build dependencies on host machine
- **Files changed:** System packages (`/usr/bin/`, `/usr/lib/`, etc.)
- **Online fetch:** ✅ Yes (apt repositories)

### Command 3.2: Set git config
```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

### Effect
- **Input:** None
- **Output:** Configures git identity (required for patch application)
- **Files changed:** `~/.gitconfig`
- **Online fetch:** ❌ No

### Command 3.3: Set environment variable and create directory
```bash
export YOCTO_WORK=${WORK}/src_setup/yocto
mkdir -p ${YOCTO_WORK}
```

### Effect
- **Input:** None
- **Output:** Creates Yocto working directory
- **Files created:** `${YOCTO_WORK}/` (empty directory)
- **Online fetch:** ❌ No

### Command 3.4: Extract Yocto recipe
```bash
cd ${YOCTO_WORK}
tar zxvf ${WORK}/src_setup/rzv2h_ai-sdk_yocto_recipe_v*.tar.gz
```

### Effect
- **Input:** `rzv2h_ai-sdk_yocto_recipe_v6.00.tar.gz`
- **Output:** Extracts Yocto layers and configuration
- **Files created:**
  ```
  ${YOCTO_WORK}/
  ├── poky/                    ← Yocto build system (NOT a git repo)
  │   ├── meta/                ← Core metadata
  │   ├── meta-poky/           ← Poky distribution
  │   ├── meta-yocto-bsp/     ← BSP examples
  │   ├── bitbake/             ← Build engine
  │   └── oe-init-build-env   ← Build environment script
  ├── meta-arm/                ← ARM architecture support
  │   ├── meta-arm/            ← ARM machine definitions
  │   └── meta-arm-toolchain/  ← ARM cross-compiler
  ├── meta-openembedded/       ← OpenEmbedded packages
  │   └── meta-oe/             ← Core OE packages
  ├── meta-renesas/            ← Renesas BSP layer
  │   ├── kas/                 ← Build configuration files
  │   ├── meta-rz-bsp/         ← Board Support Package
  │   │   ├── conf/machine/    ← Machine configurations
  │   │   ├── recipes-bsp/     ← U-Boot, TFA, Flash Writer recipes
  │   │   ├── recipes-kernel/  ← Linux kernel recipes
  │   │   └── wic/             ← WIC image layout files
  │   └── meta-rz-distro/      ← Distribution configuration
  │       └── conf/templates/rz-conf/  ← Build templates
  ├── meta-rz-features/        ← Proprietary drivers (optional)
  │   ├── meta-rz-graphics/    ← Mali GPU drivers
  │   ├── meta-rz-drpai/       ← DRP-AI drivers
  │   ├── meta-rz-opencva/     ← OpenCVA drivers
  │   └── meta-rz-codecs/      ← Video codec drivers
  └── patch/                   ← Build patches
      ├── 0000-AI_SDK-settings.patch
      ├── 0001-tesseract.patch
      └── 0002-openmp.patch
  ```
- **Online fetch:** ❌ No (local extraction)

---

## Step 4: Apply Patches (Optional)

### Command 4.1: Bus setting patch (Optional)
```bash
cp <Path>/0001-system-setting-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0001-system-setting-for-RZV2H-AI_SDK-v6.00.patch
```

### Effect
- **Input:** Bus setting patch file
- **Output:** Modifies BSP configuration for better stability with DRP-AI + MIPI/USB/Ethernet
- **Files changed:** BSP configuration files in `meta-renesas/`
- **Online fetch:** ❌ No
- **Note:** "Will improve system stability, but decrease the performance of single functions"

### Command 4.2: e-CAM22 camera driver patch (Optional)
```bash
cp <Path>/e-CAM22_CURZ*.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 -i e-CAM22_CURZ*.patch
```

### Effect
- **Input:** e-CAM22 camera driver patch (from e-con Systems)
- **Output:** Adds MIPI camera driver support
- **Files changed:** Kernel and BSP recipes
- **Online fetch:** ❌ No

### Command 4.3: DMA bug fix patch
```bash
cp <Path>/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}/meta-renesas
patch -p1 < ${YOCTO_WORK}/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch
```

### Effect
- **Input:** DMA driver bug fix patch
- **Output:** Fixes DMA driver issue
- **Files changed:** Kernel DMA driver recipe in `meta-renesas/`
- **Online fetch:** ❌ No

### Command 4.4: mmngr fix patch
```bash
cp <Path>/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < ${YOCTO_WORK}/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch
```

### Effect
- **Input:** mmngr (memory manager) fix patch
- **Output:** Fixes memory manager issue
- **Files changed:** mmngr kernel module recipe
- **Online fetch:** ❌ No

### Command 4.5: OpenCVA fix patch
```bash
cp <Path>/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < ${YOCTO_WORK}/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch
```

### Effect
- **Input:** OpenCVA fix patch
- **Output:** Fixes OpenCVA (computer vision) issue
- **Files changed:** OpenCVA recipe
- **Online fetch:** ❌ No

---

## Step 5: Initialize Build Environment

### Command
```bash
cd ${YOCTO_WORK}
TEMPLATECONF=$PWD/meta-renesas/meta-rz-distro/conf/templates/rz-conf/ source poky/oe-init-build-env build
```

### Effect
- **Input:** Template configuration from `meta-rz-distro/conf/templates/rz-conf/`
- **Output:** Creates build directory with initial configuration
- **Files created:**
  ```
  ${YOCTO_WORK}/build/
  ├── conf/
  │   ├── local.conf       ← Local build configuration
  │   └── bblayers.conf    ← Layer configuration
  └── (environment variables set: PATH, BBPATH, etc.)
  ```
- **Files changed:** `conf/bblayers.conf` (populated from template)
- **Online fetch:** ❌ No

### What `bblayers.conf` Contains (from template)
```bash
BBLAYERS ?= " \
  ${TOPDIR}/../poky/meta \
  ${TOPDIR}/../poky/meta-poky \
  ${TOPDIR}/../poky/meta-yocto-bsp \
  ${TOPDIR}/../meta-openembedded/meta-oe \
  ${TOPDIR}/../meta-openembedded/meta-python \
  ${TOPDIR}/../meta-openembedded/meta-multimedia \
  ${TOPDIR}/../meta-arm/meta-arm-toolchain \
  ${TOPDIR}/../meta-arm/meta-arm \
  ${TOPDIR}/../meta-renesas/meta-rz-bsp \
  ${TOPDIR}/../meta-renesas/meta-rz-distro \
  "
```

---

## Step 6: Add Necessary Layers

### Command 6.1: Add graphics layer
```bash
bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
```

### Effect
- **Input:** None
- **Output:** Adds Mali GPU graphics layer to build
- **Files changed:** `conf/bblayers.conf` (appends layer path)
- **Online fetch:** ❌ No

### Command 6.2: Add DRP-AI layer
```bash
bitbake-layers add-layer ../meta-rz-features/meta-rz-drpai
```

### Effect
- **Input:** None
- **Output:** Adds DRP-AI (AI acceleration) layer to build
- **Files changed:** `conf/bblayers.conf`
- **Online fetch:** ❌ No

### Command 6.3: Add OpenCVA layer
```bash
bitbake-layers add-layer ../meta-rz-features/meta-rz-opencva
```

### Effect
- **Input:** None
- **Output:** Adds OpenCVA (computer vision) layer to build
- **Files changed:** `conf/bblayers.conf`
- **Online fetch:** ❌ No

### Command 6.4: Add codecs layer
```bash
bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
```

### Effect
- **Input:** None
- **Output:** Adds video codec layer to build
- **Files changed:** `conf/bblayers.conf`
- **Online fetch:** ❌ No

### Command 6.5: Add e-con Systems layer (if using e-CAM22)
```bash
bitbake-layers add-layer ../meta-econsys
```

### Effect
- **Input:** None
- **Output:** Adds e-con Systems camera support layer
- **Files changed:** `conf/bblayers.conf`
- **Online fetch:** ❌ No

---

## Step 7: Apply Build Setting Patches

### Command 7.1: AI SDK settings patch
```bash
cd ${YOCTO_WORK}/build
patch -p1 < ../patch/0000-AI_SDK-settings.patch
```

### Effect
- **Input:** `0000-AI_SDK-settings.patch`
- **Output:** Modifies `conf/local.conf` with AI SDK settings
- **Files changed:** `conf/local.conf`
- **What it adds:**
  ```bash
  BB_NO_NETWORK = "1"                    # Offline build mode
  BB_GENERATE_MIRROR_TARBALLS = "1"      # Generate mirror tarballs
  BB_GENERATE_SHALLOW_TARBALLS = "1"     # Use shallow git clones
  BB_GIT_SHALLOW = "1"                   # Enable git shallow
  BB_GIT_SHALLOW_DEPTH = "1"             # Shallow depth = 1
  IMAGE_ROOTFS_EXTRA_SPACE = "6291456"   # Extra 6GB for rootfs
  WKS_FILE = "rz-image-bootpart-esd.wks" # eSD boot partition layout
  SDKIMAGE_FEATURES:append = " staticdev-pkgs dev-pkgs dbg-pkgs"
  IMAGE_INSTALL:append = " psplash"      # Boot splash screen
  IMAGE_INSTALL:append = " e2fsprogs-mke2fs"  # ext4 tools
  ```
- **Online fetch:** ❌ No

### Command 7.2: Tesseract OCR patch
```bash
patch -p1 < ../patch/0001-tesseract.patch
```

### Effect
- **Input:** `0001-tesseract.patch`
- **Output:** Adds Tesseract OCR to image
- **Files changed:** `conf/local.conf`
- **What it adds:**
  ```bash
  IMAGE_INSTALL:append = " tesseract tesseract-lang"
  ```
- **Online fetch:** ❌ No

### Command 7.3: OpenMP patch
```bash
patch -p1 < ../patch/0002-openmp.patch
```

### Effect
- **Input:** `0002-openmp.patch`
- **Output:** Adds OpenMP support to image
- **Files changed:** `conf/local.conf`
- **What it adds:**
  ```bash
  CORE_IMAGE_EXTRA_INSTALL += "libgomp libgomp-dev libgomp-staticdev"
  ```
- **Online fetch:** ❌ No

---

## Step 8: Extract OSS Package (Offline Source Cache)

### Command
```bash
cp ${WORK}/src_setup/oss_pkg_rzv_*.7z ${YOCTO_WORK}
7z x ${YOCTO_WORK}/oss_pkg_rzv_*.7z -o${YOCTO_WORK}/build
```

### Effect
- **Input:** `oss_pkg_rzv_v6.00.7z` (1411 pre-downloaded source tarballs)
- **Output:** Extracts source cache to build directory
- **Files created:**
  ```
  ${YOCTO_WORK}/build/
  ├── conf/                    ← (already exists)
  └── downloads/               ← Source cache (1411 files)
      ├── gitshallow_github.com.renesas-rz.rz_linux-cip.git_10b3443-1_rz-6.1-cip43.tar.gz
      ├── gitshallow_github.com.renesas-rz.renesas-u-boot-cip.git_8e0b787-1.tar.gz
      ├── gitshallow_github.com.renesas-rz.rzg_trusted-firmware-a.git_3c83dd6-1.tar.gz
      ├── gitshallow_github.com.renesas-rcar.mmngr_drv.git_2439802-1_rcar_gen3.tar.gz
      ├── gitshallow_github.com.renesas-rcar.vspm_drv.git_07787fc-1_rcar_gen3.tar.gz
      └── ... (1400+ other packages)
  ```
- **Online fetch:** ❌ No (extraction only)

### Why This Step Is Critical

Without this step, Yocto would need to download ~10-50GB from GitHub during the build. With this step, all sources are pre-cached locally.

---

## Step 9: Build Linux Image (Main Build)

### Command
```bash
MACHINE=rzv2h-evk bitbake core-image-weston
```

### Effect

This single command triggers the entire build pipeline. Here's what happens internally:

#### Phase 1: Parse Recipes (do_parse)
- **What:** BitBake reads all `.bb` and `.bbappend` files
- **Input:** All recipe files in all layers
- **Output:** Dependency graph
- **Online fetch:** ❌ No

#### Phase 2: Fetch (do_fetch)
- **What:** Downloads source code for each recipe
- **Input:** `SRC_URI` from each recipe
- **Output:** Source tarballs/git repos in `${YOCTO_WORK}/build/downloads/`
- **Online fetch:** ✅ YES (if not in OSS cache)

**Repositories fetched (if not cached):**

| Component | Repository URL | Branch | Commit | Recipe File |
|-----------|---------------|--------|--------|-------------|
| **Linux Kernel** | `git://github.com/renesas-rz/rz_linux-cip.git` | `rz-6.1-cip43` | `10b3443b44fe6cc8bd79f1705a1fc403f8debaca` | `linux-renesas_6.1.bb` |
| **U-Boot** | `git://github.com/renesas-rz/renesas-u-boot-cip.git` | `nobranch` | `8e0b7870026f1c7debdc503435fa51bfa3ae7006` | `u-boot_2024.07.bb` |
| **TFA** | `git://github.com/renesas-rz/rzg_trusted-firmware-a.git` | `nobranch` | `3c83dd6f498574d7e8d029c4b1545f36c6d6e083` | `trusted-firmware-a_2.10.bb` |
| **mmngr_drv** | `git://github.com/renesas-rcar/mmngr_drv.git` | `rcar_gen3` | `2439802` | `kernel-module-mmngr.bb` |
| **vspm_drv** | `git://github.com/renesas-rcar/vspm_drv.git` | `rcar_gen3` | `07787fc` | `kernel-module-vspm.bb` |
| **vspmif_drv** | `git://github.com/renesas-rcar/vspmif_drv.git` | `rcar_gen3` | `2fdb283` | `kernel-module-vspmif.bb` |
| **1000+ packages** | Various upstream URLs | Various | Various | Various |

#### Phase 3: Unpack (do_unpack)
- **What:** Extracts downloaded sources
- **Input:** Tarballs/git repos from `downloads/`
- **Output:** Extracted source in work directory
- **Files created:**
  ```
  ${YOCTO_WORK}/build/tmp/work/rzv2h_evk-poky-linux/
  ├── linux-renesas/6.1.141-cip43/git/
  │   ├── arch/arm64/boot/dts/renesas/
  │   │   ├── r9a09g057h44-rzv2h-evk.dts      ← Device tree
  │   │   ├── r9a09g057.dtsi                   ← SoC definitions
  │   │   └── rzv2h-evk-common.dtsi            ← Board config
  │   ├── drivers/
  │   ├── kernel/
  │   └── ...
  ├── u-boot/v2024.07/git/
  │   ├── board/renesas/
  │   └── ...
  ├── trusted-firmware-a/2.10/git/
  │   ├── plat/renesas/rz/
  │   └── ...
  └── ...
  ```
- **Online fetch:** ❌ No

#### Phase 4: Patch (do_patch)
- **What:** Applies patches from recipe `SRC_URI`
- **Input:** Patch files from `recipes-kernel/linux/files/`
- **Output:** Patched source code
- **Patches applied to kernel:**
  - `0001-net-stmmac-dwmac-renesas-gbeth-support-RX_CLK-runnin.patch`
  - `0002-arm64-dts-renesas-r9a09g057-Add-snps-en-tx-lpi-clock.patch`
- **Online fetch:** ❌ No

#### Phase 5: Configure (do_configure)
- **What:** Configures build system
- **Input:** Defconfig files
- **Output:** `.config` files
- **Online fetch:** ❌ No

#### Phase 6: Compile (do_compile)
- **What:** Builds all components
- **Input:** Configured source code
- **Output:** Compiled binaries
- **Components built:**
  - Linux kernel → `Image`, `.dtb` files
  - U-Boot → `u-boot.bin`, `u-boot.elf`
  - TFA → `bl2.bin`, `fip.bin`
  - Kernel modules → `.ko` files
  - Root filesystem → packages
- **Online fetch:** ❌ No

#### Phase 7: Install (do_install)
- **What:** Installs compiled files to staging area
- **Input:** Compiled binaries
- **Output:** Installed files in `${D}` (temporary install directory)
- **Online fetch:** ❌ No

#### Phase 8: Package (do_package)
- **What:** Creates deployable packages
- **Input:** Installed files
- **Output:** `.ipk`/`.deb` packages
- **Online fetch:** ❌ No

#### Phase 9: Image Creation (do_image)
- **What:** Creates root filesystem image
- **Input:** All packages
- **Output:** Root filesystem
- **Online fetch:** ❌ No

#### Phase 10: WIC Image Creation (do_image_wic)
- **What:** Creates bootable SD card image
- **Input:** Kernel, DTB, U-Boot, TFA, rootfs
- **Output:** `.wic.gz` file
- **WIC layout** (from `rz-image-bootpart-esd.wks`):
  ```
  Partition 1: bl2_bp_esd-${MACHINE}.bin  (raw, no table)
  Partition 2: fip-${MACHINE}.bin         (raw, offset 768s)
  Partition 3: bootloader                  (FAT, contains DTB, kernel)
  Partition 4: root                        (ext4, rootfs)
  ```
- **Online fetch:** ❌ No

---

## Step 10: Build Cross Compiler SDK (Optional)

### Command
```bash
MACHINE=rzv2h-evk bitbake core-image-weston -c populate_sdk
```

### Effect
- **Input:** Built image
- **Output:** Cross-compiler SDK installer
- **Files created:**
  ```
  ${YOCTO_WORK}/build/tmp/deploy/sdk/
  └── rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh
  ```
- **Online fetch:** ❌ No

---

## Output Files

After the build completes, all output files are in:

```
${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk/
```

### All Output Files

| File | Description | Size |
|------|-------------|------|
| `bl2_bp_esd-rzv2h-evk.bin` | BL2 for eSD boot | ~256KB |
| `bl2_bp_spi-rzv2h-evk.bin` | BL2 for SPI boot | ~256KB |
| `bl2_bp_mmc-rzv2h-evk.bin` | BL2 for MMC boot | ~256KB |
| `fip-rzv2h-evk.bin` | FIP (contains U-Boot + TFA BL31) | ~4MB |
| `Flash_Writer_SCIF_RZV2H_DEV_INTERNAL_MEMORY.mot` | Flash writer for SCIF | ~100KB |
| `Image` | Linux kernel binary | ~30MB |
| `r9a09g057h44-rzv2h-evk.dtb` | Device Tree Blob | ~100KB |
| `r9a09g057h44-rzv2h-evk-ver2.dtb` | Device Tree (ver2) | ~100KB |
| `core-image-weston-rzv2h-evk.rootfs.ext4` | ext4 rootfs | ~16GB |
| `core-image-weston-rzv2h-evk.rootfs.tar.gz` | tar.gz rootfs | ~8GB |
| `core-image-weston-rzv2h-evk.rootfs.wic.gz` | WIC SD card image | ~16GB |
| `core-image-weston-rzv2h-evk.rootfs.wic.bmap` | Block map for bmaptool | ~100KB |
| `rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh` | SDK installer (if built) | ~500MB |

### Output Files by Boot Case

#### eSD Boot Case (Default)

**Files needed:**

| File | Role | Placement |
|------|------|-----------|
| `bl2_bp_esd-rzv2h-evk.bin` | BL2 bootloader (eSD variant) | Raw partition 1 on SD card |
| `fip-rzv2h-evk.bin` | FIP package (contains U-Boot BL33 + TFA BL31) | Raw partition 2 on SD card (offset 768s) |
| `Image` | Linux kernel | FAT partition 3 (`/boot/`) |
| `r9a09g057h44-rzv2h-evk.dtb` | Device Tree Blob | FAT partition 3 (`/boot/`) |
| `core-image-weston-rzv2h-evk.rootfs.ext4` | Root filesystem | ext4 partition 4 |

**WIC layout** (from `rz-image-bootpart-esd.wks`):
```
┌─────────────────────────────────────────────────────────────┐
│ Partition 1: bl2_bp_esd-rzv2h-evk.bin (raw, no table)      │
├─────────────────────────────────────────────────────────────┤
│ Partition 2: fip-rzv2h-evk.bin (raw, offset 768s)          │
├─────────────────────────────────────────────────────────────┤
│ Partition 3: FAT (bootloader files)                         │
│   ├── Image                                                 │
│   └── r9a09g057h44-rzv2h-evk.dtb                           │
├─────────────────────────────────────────────────────────────┤
│ Partition 4: ext4 (rootfs)                                  │
│   ├── /boot/                                                │
│   ├── /etc/                                                 │
│   ├── /usr/                                                 │
│   └── ...                                                   │
└─────────────────────────────────────────────────────────────┘
```

**To flash:**
```bash
# Using bmaptool (recommended)
sudo bmaptool copy core-image-weston-rzv2h-evk.rootfs.wic.gz /dev/sdX

# Or using dd
gunzip core-image-weston-rzv2h-evk.rootfs.wic.gz
sudo dd if=core-image-weston-rzv2h-evk.rootfs.wic of=/dev/sdX bs=4M
```

#### SPI Flash Boot Case

**Files needed:**

| File | Role | Placement |
|------|------|-----------|
| `bl2_bp_spi-rzv2h-evk.bin` | BL2 bootloader (SPI variant) | SPI flash at 0x00000000 |
| `fip-rzv2h-evk.bin` | FIP package | SPI flash at 0x00100000 |
| `Image` | Linux kernel | eSD/ext4 partition |
| `r9a09g057h44-rzv2h-evk.dtb` | Device Tree Blob | eSD/ext4 partition |
| `core-image-weston-rzv2h-evk.rootfs.ext4` | Root filesystem | eSD/ext4 partition |
| `Flash_Writer_SCIF_RZV2H_DEV_INTERNAL_MEMORY.mot` | Flash writer | Loaded via SCIF (serial) |

**To flash SPI:**
1. Load `Flash_Writer_SCIF_RZV2H_DEV_INTERNAL_MEMORY.mot` via SCIF
2. Flash `bl2_bp_spi-rzv2h-evk.bin` to SPI at 0x00000000
3. Flash `fip-rzv2h-evk.bin` to SPI at 0x00100000

#### MMC/eMMC Boot Case

**Files needed:**

| File | Role | Placement |
|------|------|-----------|
| `bl2_bp_mmc-rzv2h-evk.bin` | BL2 bootloader (MMC variant) | eMMC boot partition |
| `fip-rzv2h-evk.bin` | FIP package | eMMC boot partition |
| `Image` | Linux kernel | eMMC/ext4 partition |
| `r9a09g057h44-rzv2h-evk.dtb` | Device Tree Blob | eMMC/ext4 partition |
| `core-image-weston-rzv2h-evk.rootfs.ext4` | Root filesystem | eMMC/ext4 partition |

#### SDK Development Case

**Files needed:**

| File | Role | Placement |
|------|------|-----------|
| `rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh` | Cross-compiler SDK | Host PC (`/opt/poky/`) |

**To install:**
```bash
sh rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh
source /opt/poky/*/environment-setup-cortexa55-poky-linux
```

#### Summary: Files Grouped by Use Case

| Use Case | Files | Total Size |
|----------|-------|------------|
| **eSD Boot (complete)** | `bl2_bp_esd*.bin` + `fip*.bin` + `Image` + `*.dtb` + `*.rootfs.wic.gz` | ~16GB |
| **SPI Boot (complete)** | `bl2_bp_spi*.bin` + `fip*.bin` + `Flash_Writer*.mot` + `Image` + `*.dtb` + `*.rootfs.ext4` | ~16GB |
| **MMC Boot (complete)** | `bl2_bp_mmc*.bin` + `fip*.bin` + `Image` + `*.dtb` + `*.rootfs.ext4` | ~16GB |
| **Development (SDK)** | `*-toolchain-*.sh` | ~500MB |
| **Update kernel only** | `Image` + `*.dtb` | ~30MB |
| **Update bootloader only** | `bl2_bp_*.bin` + `fip*.bin` | ~5MB |

---

## Error Recovery

### If build fails:
```bash
cd ${YOCTO_WORK}/build
MACHINE=rzv2h-evk bitbake core-image-weston -c cleanall
```

Then re-run:
```bash
MACHINE=rzv2h-evk bitbake core-image-weston
```

### If specific recipe fails:
```bash
# Clean specific recipe
MACHINE=rzv2h-evk bitbake linux-renesas -c cleanall

# Rebuild specific recipe
MACHINE=rzv2h-evk bitbake linux-renesas
```

---

## Summary: Local vs Online

| Step | Command | Local Files? | Online Fetch? |
|------|---------|--------------|---------------|
| 1 | `printenv WORK` | ❌ | ❌ |
| 2 | `unzip RTK0EF0180F*.zip` | ✅ | ❌ |
| 3.1 | `apt install ...` | ❌ | ✅ |
| 3.2 | `git config` | ❌ | ❌ |
| 3.4 | `tar zxvf ...tar.gz` | ✅ | ❌ |
| 4.x | `patch -p1 < ...` | ✅ | ❌ |
| 5 | `source oe-init-build-env` | ✅ | ❌ |
| 6.x | `bitbake-layers add-layer` | ✅ | ❌ |
| 7.x | `patch -p1 < ...` | ✅ | ❌ |
| 8 | `7z x oss_pkg_rzv_*.7z` | ✅ | ❌ |
| 9 | `bitbake core-image-weston` | ✅ (if OSS extracted) | ✅ (if OSS not extracted) |
| 10 | `bitbake -c populate_sdk` | ✅ | ❌ |

---

## Key Insight: Where Device Tree Files Come From

The device tree files (`r9a09g057h44-rzv2h-evk.dts`, etc.) are **NOT in your local folder**. They come from the Linux kernel repository:

```
Repository: git://github.com/renesas-rz/rz_linux-cip.git
Branch: rz-6.1-cip43
Commit: 10b3443b44fe6cc8bd79f1705a1fc403f8debaca
Path: arch/arm64/boot/dts/renesas/
```

After the build, they appear at:
```
${YOCTO_WORK}/build/tmp/work/rzv2h_evk-poky-linux/linux-renesas/6.1.141-cip43/git/arch/arm64/boot/dts/renesas/
```

If you extract the OSS package, the kernel source is pre-cached in:
```
${YOCTO_WORK}/build/downloads/gitshallow_github.com.renesas-rz.rz_linux-cip.git_10b3443-1_rz-6.1-cip43.tar.gz
```

---

## Device Tree Build Tracking — Full Step Check

### What is the Final Device Tree?

The final device tree used by Linux is NOT a single file. It's the result of:

```
SoC dtsi (r9a09g057.dtsi)           ← Defines ALL peripherals (disabled)
    +
Board dtsi (rzv2h-evk-common.dtsi)  ← Enables specific peripherals
    +
Connector dtsi (rzv2-evk-cn15-sd.dtsi) ← SD card connector config
    +
Patches from layers                  ← Add/modify peripheral nodes
    +
Macro overrides (#define)            ← Conditional peripheral selection
    =
Final DTB (compiled binary)
```

### Step-by-Step Device Tree Build Chain

#### Step A: Kernel Source (do_fetch + do_unpack)

**Source:** `git://github.com/renesas-rz/rz_linux-cip.git` branch `rz-6.1-cip43`

**Files extracted:**
```
${WORK}/tmp/work/rzv2h_evk-poky-linux/linux-renesas/6.1.141-cip43/git/
└── arch/arm64/boot/dts/renesas/
    ├── r9a09g057.dtsi              ← SoC-level (ALL peripherals, disabled)
    ├── r9a09g057h44-rzv2h-evk.dts  ← Top-level board file (includes others)
    ├── rzv2h-evk-common.dtsi       ← Board-level (enables peripherals)
    └── rzv2-evk-cn15-sd.dtsi       ← SD connector config
```

#### Step B: Kernel Patches (do_patch)

**Patches that modify device tree:**

| Patch | File Modified | Change |
|-------|---------------|--------|
| `0002-arm64-dts-renesas-r9a09g057-Add-snps-en-tx-lpi-clock.patch` | `r9a09g057.dtsi` | Adds `snps,en-tx-lpi-clockgating` to eth0, eth1 |
| `codecs-0001-add-drp-property-to-devicetree.patch` | `r9a09g057.dtsi` + `rzv2h-evk-common.dtsi` | Adds `drp1` node, enables it |
| `drpai-0001-add-drpai-property-to-devicetree.patch` | `r9a09g057.dtsi` + `rzv2h-evk-common.dtsi` | Adds `drpai0` node, enables it |
| `graphics-0001-GPU-driver-remove-power-domains-of-GPU.patch` | `r9a09g057.dtsi` | Removes `power-domains` from GPU node |

#### Step C: Device Tree Compilation (do_compile)

**Input:** All `.dts` and `.dtsi` files (after patches)
**Output:** `r9a09g057h44-rzv2h-evk.dtb` (compiled binary)

**Command (internal):**
```bash
dtc -I dts -O dtb -o r9a09g057h44-rzv2h-evk.dtb r9a09g057h44-rzv2h-evk.dts
```

#### Step D: DTB Deployment (do_deploy)

**Input:** `r9a09g057h44-rzv2h-evk.dtb`
**Output:** Copied to `${DEPLOYDIR}/images/rzv2h-evk/`

### How to Check the Final Device Tree

After the build, decompile the DTB to see the final device tree:

```bash
# Find the DTB
find ${YOCTO_WORK}/build/tmp/ -name "r9a09g057h44-rzv2h-evk.dtb" 2>/dev/null

# Decompile to DTS
dtc -I dtb -O dts r9a09g057h44-rzv2h-evk.dtb > final_device_tree.dts

# Search for enabled peripherals
grep -A2 "status" final_device_tree.dts | grep "okay"
```

### Peripheral Tracking Checklist

Use this checklist to verify which peripherals are in the final device tree:

#### Base Peripherals (from `r9a09g057.dtsi` + `rzv2h-evk-common.dtsi`)

| Peripheral | Node | Status in SoC dtsi | Status in Board dtsi | Final Status | Conditional? |
|------------|------|--------------------|---------------------|--------------|--------------|
| SCIF (Console) | `scif` | disabled | okay | ✅ Enabled | No |
| Ethernet 0 | `eth0` | disabled | okay | ✅ Enabled | No |
| Ethernet 1 | `eth1` | disabled | okay | ✅ Enabled | No |
| USB OHCI 0 | `ohci0` | disabled | okay | ✅ Enabled | No |
| USB EHCI 0 | `ehci0` | disabled | okay | ✅ Enabled | No |
| USB xHCI 0 | `xhci0` | disabled | okay | ✅ Enabled | No |
| SDHI 1 | `sdhi1` | disabled | okay | ✅ Enabled | No |
| XSPI | `xspi` | disabled | okay | ✅ Enabled | No |
| GPU | `gpu` | disabled | okay | ✅ Enabled | No |
| Display | `du` | disabled | okay | ✅ Enabled | No |
| MIPI DSI | `dsi0` | disabled | okay | ✅ Enabled | No |
| Camera CRU0-2 | `cru0-2` | disabled | okay | ✅ Enabled | No |
| I2C 0 | `i2c0` | disabled | okay | ✅ Enabled | No |
| I2C 1 | `i2c1` | disabled | okay | ✅ Enabled | No |
| I2C 3 | `i2c3` | disabled | okay | ✅ Enabled | No |
| I2C 6 | `i2c6` | disabled | okay | ✅ Enabled | No |
| I2C 8 | `i2c8` | disabled | okay | ✅ Enabled | No |
| OSTM 0-7 | `ostm0-7` | disabled | okay | ✅ Enabled | No |
| Watchdog 1 | `wdt1` | disabled | okay | ✅ Enabled | No |
| ADC | `adc` | disabled | okay | ✅ Enabled | No |
| RTC | `rtc` | disabled | okay | ✅ Enabled | No |

#### Conditional Peripherals

| Peripheral | Node | Condition | Default | Final Status |
|------------|------|-----------|---------|--------------|
| I2C 2 | `i2c2` | `I2C2_I3C_SEL=0` | Enabled | ✅ Enabled |
| I2C 7 | `i2c7` | `I2C7_POEG_SEL=0` | Enabled | ✅ Enabled |
| I3C | `i3c` | `I2C2_I3C_SEL=1` | Disabled | ❌ Disabled |
| CRU3/CSI23 | `cru3/csi23` | `I2C7_POEG_SEL=0` | Enabled | ✅ Enabled |
| CAN-FD | `canfd` | `SEL_CAN01_HEADER=1` | Enabled | ✅ Enabled |
| SPI 2 | `rspi2` | `RSPI2_RSCI9_SEL=0` | Enabled | ✅ Enabled |
| PCIe 0 | `pcie0` | `SEL_PCIE_MODE=0` | Enabled | ✅ Enabled |
| SCI4 | `sci4` | `SEL_SCI4_CAN01=1` | Disabled | ❌ Disabled |
| SCI5 | `sci5` | `RSCI5_SEL=RSCI_UART` | Enabled | ✅ Enabled |
| SCI9 | `sci9` | `RSPI2_RSCI9_SEL=1` | Disabled | ❌ Disabled |
| POEG A0 | `poega0` | `I2C7_POEG_SEL=1` | Disabled | ❌ Disabled |

#### Patches That Add/Modify Peripherals

| Peripheral | Node | Added By Patch | Final Status |
|------------|------|----------------|--------------|
| DRP-AI | `drpai0` | `drpai-0001-add-drpai-property-to-devicetree.patch` | ✅ Enabled (if DRP-AI layer added) |
| DRP-B | `drp1` | `codecs-0001-add-drp-property-to-devicetree.patch` | ✅ Enabled (if Codecs layer added) |
| GPU power-domains | `gpu` | `graphics-0001-GPU-driver-remove-power-domains-of-GPU.patch` | Modified (removed power-domains) |
| Ethernet LPI | `eth0/eth1` | `0002-arm64-dts-renesas-r9a09g057-Add-snps-en-tx-lpi-clock.patch` | Modified (added LPI clockgating) |

### How to Verify Final Device Tree

After build completes, run these commands:

```bash
# 1. Find the DTB
DTB_PATH=$(find ${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk/ -name "r9a09g057h44-rzv2h-evk.dtb" | head -1)

# 2. Decompile
dtc -I dtb -O dts ${DTB_PATH} > /tmp/final_rzv2h.dts

# 3. Count enabled peripherals
echo "=== Enabled peripherals ==="
grep -c 'status = "okay"' /tmp/final_rzv2h.dts

# 4. List all enabled peripherals
grep -B5 'status = "okay"' /tmp/final_rzv2h.dts | grep "compatible\|@"

# 5. Check specific peripherals
echo "=== Ethernet ==="
grep -A10 "eth0:" /tmp/final_rzv2h.dts | grep "status"
echo "=== DRP-AI ==="
grep -A10 "drpai" /tmp/final_rzv2h.dts | grep "status"
echo "=== GPU ==="
grep -A10 "gpu:" /tmp/final_rzv2h.dts | grep "status\|power-domains"

# 6. Check conditional macros effect
echo "=== I2C7 ==="
grep -A5 "i2c7:" /tmp/final_rzv2h.dts | grep "status"
echo "=== CAN-FD ==="
grep -A5 "canfd:" /tmp/final_rzv2h.dts | grep "status"
```

### Summary: What Determines the Final Device Tree

```
┌─────────────────────────────────────────────────────────────────┐
│                    FINAL DEVICE TREE                             │
│                                                                 │
│  = r9a09g057.dtsi (SoC base, all disabled)                     │
│    + rzv2h-evk-common.dtsi (board enables)                     │
│    + rzv2-evk-cn15-sd.dtsi (SD connector)                      │
│    + Patch: 0002-arm64-dts-renesas-r9a09g057-Add-snps-en-tx-   │
│      lpi-clock.patch (Ethernet LPI)                            │
│    + Patch: drpai-0001 (DRP-AI node, if layer added)           │
│    + Patch: codecs-0001 (DRP-B node, if layer added)           │
│    + Patch: graphics-0001 (GPU power-domains removal)          │
│    + Conditional macros (#define in .dts)                       │
│                                                                 │
│  Compiled by: dtc (device tree compiler)                        │
│  Output: r9a09g057h44-rzv2h-evk.dtb                            │
└─────────────────────────────────────────────────────────────────┘
```

### Checklist to Know the Final Peripheral State

| # | Check | How to Verify |
|---|-------|---------------|
| 1 | Which layers are added? | `cat ${YOCTO_WORK}/build/conf/bblayers.conf` |
| 2 | Which patches are applied? | Check recipe `.bb` and `.bbappend` files |
| 3 | What are the conditional macro values? | Check `r9a09g057h44-rzv2h-evk.dts` top section |
| 4 | What does the final DTB contain? | `dtc -I dtb -O dts *.dtb` |
| 5 | Which peripherals have `status = "okay"`? | `grep 'status = "okay"' final.dts` |
| 6 | Are DRP-AI/DRP-B nodes present? | `grep -i "drp\|drpai" final.dts` |
| 7 | Is GPU power-domains removed? | `grep "power-domains" final.dts` (should be empty for GPU) |
