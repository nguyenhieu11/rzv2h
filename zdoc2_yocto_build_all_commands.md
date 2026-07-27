# RZ/V2H Yocto Build — All Commands Step by Step

## Environment Setup

```bash
# Set working directory
export WORK=/home/hieu/build-rzv2h
```

## Step 1: Verify Environment Variable

```bash
printenv WORK
```

## Step 2: Extract RZ/V2H AI SDK Source Code

```bash
# Create working directory
mkdir -p ${WORK}/src_setup

# Move to working directory
cd ${WORK}/src_setup

# Extract zip file
unzip ${WORK}/RTK0EF0180F06000SJ_linux-src.zip -d ${WORK}/src_setup

# Verify contents
ls -1 ${WORK}/src_setup
```

## Step 3: Install Necessary Software

### 3.1: Install GCC 13 (REQUIRED for GCC 13.4.0 cross-compiler build)

The RZ/V2H AI SDK requires building GCC 13.4.0, which needs GCC 13+ on the host.

```bash
# Add Ubuntu Toolchain PPA for GCC 13
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt-get update

# Install GCC 13
sudo apt-get install -y gcc-13 g++-13

# Set GCC 13 as default
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100

# Verify GCC version (must be 13.x)
gcc --version
g++ --version
```

### 3.2: Install Other Dependencies

```bash
sudo apt-get update
sudo apt install -y build-essential chrpath cpio debianutils diffstat file \
gawk git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo \
unzip wget xz-utils zstd bmap-tools p7zip-full
```

## Step 4: Set Git Config

```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

## Step 5: Setup Yocto Working Directory

```bash
# Set environment variable
export YOCTO_WORK=${WORK}/src_setup/yocto
mkdir -p ${YOCTO_WORK}

# Extract Yocto recipe
cd ${YOCTO_WORK}
tar zxvf ${WORK}/src_setup/rzv2h_ai-sdk_yocto_recipe_v6.00.tar.gz

# Verify contents
ls -la ${YOCTO_WORK}
```

## Step 6: Apply Patches (Optional)

### 6.1: Bus setting patch (Optional)

```bash
cd ${YOCTO_WORK}
patch -p1 < ${WORK}/0001-system-setting-for-RZV2H-AI_SDK-v6.00.patch
```

### 6.2: DMA bug fix patch

```bash
cp ${WORK}/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch ${YOCTO_WORK}/
cd ${YOCTO_WORK}/meta-renesas
patch -p1 < ${YOCTO_WORK}/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch
```

### 6.3: mmngr fix patch

```bash
cp ${WORK}/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}/
cd ${YOCTO_WORK}
patch -p1 < ${YOCTO_WORK}/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch
```

### 6.4: OpenCVA fix patch

```bash
cp ${WORK}/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}/
cd ${YOCTO_WORK}
patch -p1 < ${YOCTO_WORK}/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch
```

## Step 7: Initialize Build Environment

```bash
cd ${YOCTO_WORK}
TEMPLATECONF=$PWD/meta-renesas/meta-rz-distro/conf/templates/rz-conf/ source poky/oe-init-build-env build
```

## Step 8: Add Necessary Layers

```bash
# Source build environment (if not already sourced)
cd ${YOCTO_WORK}/build
source ${YOCTO_WORK}/poky/oe-init-build-env ${YOCTO_WORK}/build

# Add layers
bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
bitbake-layers add-layer ../meta-rz-features/meta-rz-drpai
bitbake-layers add-layer ../meta-rz-features/meta-rz-opencva
bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
```

## Step 9: Integrate Multi-OS Package (for CM33/CR8 Support)

### 9.1: Extract Multi-OS Package

```bash
cd ${YOCTO_WORK}
tar zxvf ${WORK}/r01an8260ej0410-rz-multi-os-pkg/meta-rz-features_multi-os_v4.1.0.tar.gz
```

### 9.2: Add Multi-OS layer

```bash
cd ${YOCTO_WORK}/build
source ${YOCTO_WORK}/poky/oe-init-build-env ${YOCTO_WORK}/build
bitbake-layers add-layer ../meta-rz-features/meta-rz-multi-os/meta-rzv/meta-rzv2h
```

### 9.3: Enable CM33/CR8 invocation from u-boot

```bash
# Edit layer.conf file:
# ${YOCTO_WORK}/meta-rz-features/meta-rz-multi-os/meta-rzv/meta-rzv2h/conf/layer.conf
#
# Uncomment this line:
# MACHINE_FEATURES:append = " RZ_SRAM_REGION_ACCESS"
#
# Keep these lines commented:
# #MACHINE_FEATURES:append = " RZ_REMOTEPROC"
# #MACHINE_FEATURES:append = " RZ_CM33_COLDBOOT"
# #MACHINE_FEATURES:append = " RZ_CM33_FIRMWARE_LOAD"
# #MACHINE_FEATURES:append = " RZ_CA55_CPU_CLOCKUP"
```

## Step 10: Apply Build Setting Patches

```bash
cd ${YOCTO_WORK}/build

# Apply AI SDK settings patch
patch -p1 < ../patch/0000-AI_SDK-settings.patch

# Apply Tesseract OCR patch
patch -p1 < ../patch/0001-tesseract.patch

# Apply OpenMP patch
patch -p1 < ../patch/0002-openmp.patch
```

## Step 11: Enable Network for OpenAMP Sources

```bash
# Edit conf/local.conf and change:
# BB_NO_NETWORK = "1"
# To:
# BB_NO_NETWORK = "0"
```

## Step 12: Extract OSS Package (Offline Source Cache)

```bash
cp ${WORK}/src_setup/oss_pkg_rzv_v6.00.7z ${YOCTO_WORK}/
7z x ${YOCTO_WORK}/oss_pkg_rzv_v6.00.7z -o${YOCTO_WORK}/build
```

## Step 13: Build Linux Image (Main Build)

```bash
# Start build in background
cd ${YOCTO_WORK}/build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &

# Check build progress
tail -f ${YOCTO_WORK}/build/build.log

# Check if bitbake is running
ps aux | grep bitbake | grep -v grep
```

## Step 14: Build Cross Compiler SDK (Optional)

```bash
MACHINE=rzv2h-evk bitbake core-image-weston -c populate_sdk
```

## Error Recovery

### If build fails:

```bash
cd ${YOCTO_WORK}/build
MACHINE=rzv2h-evk bitbake core-image-weston -c cleanall
```

### If specific recipe fails:

```bash
# Clean specific recipe
MACHINE=rzv2h-evk bitbake linux-renesas -c cleansstate

# Rebuild specific recipe
MACHINE=rzv2h-evk bitbake linux-renesas
```

### Stop build process:

```bash
pkill -9 bitbake
pkill -9 -f "bitbake-server"
```

## Output Files Location

```
${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk/
```

## Quick Reference: All Commands in Order

```bash
# 1. Set environment
export WORK=/home/hieu/build-rzv2h

# 2. Extract AI SDK
mkdir -p ${WORK}/src_setup
cd ${WORK}/src_setup
unzip ${WORK}/RTK0EF0180F06000SJ_linux-src.zip -d ${WORK}/src_setup

# 3. Install GCC 13 (REQUIRED - host must have GCC 13+ to build GCC 13.4.0)
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install -y gcc-13 g++-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100
gcc --version  # Verify: must show 13.x

# 3b. Install other dependencies
sudo apt install -y build-essential chrpath cpio debianutils diffstat file \
gawk git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo \
unzip wget xz-utils zstd bmap-tools p7zip-full

# 4. Configure git
git config --global user.email "you@example.com"
git config --global user.name "Your Name"

# 5. Setup Yocto
export YOCTO_WORK=${WORK}/src_setup/yocto
mkdir -p ${YOCTO_WORK}
cd ${YOCTO_WORK}
tar zxvf ${WORK}/src_setup/rzv2h_ai-sdk_yocto_recipe_v6.00.tar.gz

# 6. Apply patches
cd ${YOCTO_WORK}
patch -p1 < ${WORK}/0001-system-setting-for-RZV2H-AI_SDK-v6.00.patch
cp ${WORK}/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch ${YOCTO_WORK}/
cd ${YOCTO_WORK}/meta-renesas
patch -p1 < ${YOCTO_WORK}/0001-linux-renesas-add-bug-fix-for-DMAC-driver-1.patch
cd ${YOCTO_WORK}
cp ${WORK}/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}/
patch -p1 < ${YOCTO_WORK}/0002-fix-mmngr-issue-for-RZV2H-AI_SDK-v6.00.patch
cp ${WORK}/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch ${YOCTO_WORK}/
patch -p1 < ${YOCTO_WORK}/0003-fix-opencva-issue-for-RZV2H-AI_SDK-v6.00.patch

# 7. Initialize build environment
cd ${YOCTO_WORK}
TEMPLATECONF=$PWD/meta-renesas/meta-rz-distro/conf/templates/rz-conf/ source poky/oe-init-build-env build

# 8. Add layers
bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
bitbake-layers add-layer ../meta-rz-features/meta-rz-drpai
bitbake-layers add-layer ../meta-rz-features/meta-rz-opencva
bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs

# 9. Integrate Multi-OS Package
cd ${YOCTO_WORK}
tar zxvf ${WORK}/r01an8260ej0410-rz-multi-os-pkg/meta-rz-features_multi-os_v4.1.0.tar.gz
cd ${YOCTO_WORK}/build
bitbake-layers add-layer ../meta-rz-features/meta-rz-multi-os/meta-rzv/meta-rzv2h

# 10. Edit layer.conf for CM33/CR8 support
# Uncomment: MACHINE_FEATURES:append = " RZ_SRAM_REGION_ACCESS"

# 11. Apply build patches
cd ${YOCTO_WORK}/build
patch -p1 < ../patch/0000-AI_SDK-settings.patch
patch -p1 < ../patch/0001-tesseract.patch
patch -p1 < ../patch/0002-openmp.patch

# 12. Edit local.conf for network access
# Change: BB_NO_NETWORK = "0"

# 13. Extract OSS package
cp ${WORK}/src_setup/oss_pkg_rzv_v6.00.7z ${YOCTO_WORK}/
7z x ${YOCTO_WORK}/oss_pkg_rzv_v6.00.7z -o${YOCTO_WORK}/build

# 14. Start build
cd ${YOCTO_WORK}/build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &

# 15. Monitor build
tail -f ${YOCTO_WORK}/build/build.log
```

## Notes

- The build takes several hours to complete
- Ensure at least 200GB free disk space
- The build log is at: `${YOCTO_WORK}/build/build.log`
- Output files are at: `${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk/`

---

## Issues Encountered During Build & Solutions

### Issue 1: Missing Dependencies (gcc, git, etc.)

**Symptom**: Commands like `git`, `gcc`, `bitbake-layers` not found.

**Cause**: Required packages not installed.

**Solution**:
```bash
sudo apt-get update
sudo apt install -y build-essential chrpath cpio debianutils diffstat file \
gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo \
unzip wget xz-utils zstd bmap-tools p7zip-full
```

---

### Issue 2: Build Interrupted / Bitbake Stopped Unexpectedly

**Symptom**: Bitbake process disappears, build log stops updating.

**Cause**: Session timeout, OOM killer, or system restart.

**Solution**:
```bash
# Simply restart the build - Yocto resumes from cache
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```

---

### Issue 3: GCC Cross-Compiler Build Fails — Missing Source Files

**Symptom**:
```
cat: .../work-shared/gcc-13.4.0-r0/gcc-13.4.0/gcc/defaults.h: No such file or directory
```
or
```
make: *** No rule to make target 'configure-gcc'. Stop.
```

**Cause**: GCC source tree not properly unpacked in `work-shared` directory.

**Solution**:
```bash
# Kill bitbake
pkill -9 bitbake; pkill -9 -f "bitbake-server"

# Remove corrupted GCC directories
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/gcc
rm -rf ${YOCTO_WORK}/build/tmp/work-shared/gcc-13.4.0-r0
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/gcc*

# Manually extract GCC source
mkdir -p ${YOCTO_WORK}/build/tmp/work-shared/gcc-13.4.0-r0
cd ${YOCTO_WORK}/build/tmp/work-shared/gcc-13.4.0-r0
tar -xf ${YOCTO_WORK}/build/downloads/gcc-13.4.0.tar.xz

# Restart build
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```

---

### Issue 4: GCC Build Fails — Host Compiler Too Old

**Symptom**:
```
g++: error: unrecognized command-line option '-fcanon-prefix-map'
```

**Cause**: Host GCC version < 13. GCC 13.4.0 requires `-fcanon-prefix-map` flag.

**Prevention**: Install GCC 13 BEFORE starting build (see Step 3.1 above).

**Solution (if already encountered)**:
```bash
# Install GCC 13 from Ubuntu Toolchain PPA
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install -y gcc-13 g++-13

# Set GCC 13 as default
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-13 100
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-13 100

# Verify
gcc --version  # Should show 13.x
```

---

### Issue 5: GCC Build Fails — Missing Symlinks (aarch64-option-extensions.def)

**Symptom**:
```
./config/aarch64/aarch64.h:164:10: fatal error: aarch64-option-extensions.def: No such file or directory
```

**Cause**: GCC out-of-tree build doesn't create symlinks for all config files.

**Solution**:
```bash
# Kill bitbake
pkill -9 bitbake; pkill -9 -f "bitbake-server"

# Create symlinks for all aarch64 config files
BUILD_DIR="${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/gcc/13.4.0/gcc-13.4.0/build.aarch64-poky-linux.aarch64-poky-linux/gcc"
SOURCE_DIR="${YOCTO_WORK}/build/tmp/work-shared/gcc-13.4.0-r0/gcc-13.4.0/gcc"

mkdir -p ${BUILD_DIR}/config/aarch64
for f in ${SOURCE_DIR}/config/aarch64/*; do
    fname=$(basename "$f")
    ln -sf "$f" "${BUILD_DIR}/config/aarch64/${fname}"
done

# Restart build
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```

---

### Issue 6: GCC Package QA Error — installed-vs-shipped

**Symptom**:
```
ERROR: QA Issue: gcc: Files/directories were installed but not shipped in any package:
  /usr/lib/libcc1.so.0.0.0
  /usr/lib/libcc1.so
  /usr/lib/libcc1.so.0
```

**Cause**: GCC installs `libcc1.so` files not included in any package.

**Solution**:
```bash
# Add to conf/local.conf
echo 'INSANE_SKIP:pn-gcc += "installed-vs-shipped"' >> ${YOCTO_WORK}/build/conf/local.conf

# Clean GCC package step and restart
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/gcc-13.4.0*do_package*
```

---

### Issue 7: Ghostscript Build Fails — Tesseract Undefined References

**Symptom**:
```
undefined reference to `tesseract::Plumbing::Serialize...'
```

**Cause**: Ghostscript linking issue with Tesseract OCR library.

**Solution**:
```bash
# Clean ghostscript and restart
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/ghostscript
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/ghostscript*
```

---

### Issue 8: Boost Build Fails — dwarfsrcfiles Error

**Symptom**:
```
dwarfsrcfiles: .../libboost_log_setup.a: not a valid ELF file
```

**Cause**: Corrupted boost build artifacts.

**Solution**:
```bash
# Clean boost and restart
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/boost
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/boost*
```

---

### Issue 9: Disk Space Full During Build

**Symptom**: Build stops, `df` shows 100% usage.

**Cause**: Build artifacts consume more disk than available.

**Solution**:
```bash
# Emergency cleanup - remove large build artifacts
rm -rf ${YOCTO_WORK}/build/tmp/work/x86_64-linux/rust-native
rm -rf ${YOCTO_WORK}/build/tmp/work/x86_64-linux/cargo-native
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/boost
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/ghostscript

# Check disk
df -h ${WORK}

# Restart build
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```

**Prevention**: Ensure at least 200GB free disk space before starting build.

---

### Issue 10: Bitbake Server Refused Shutdown

**Symptom**:
```
Server refused shutdown. Remaining client fds: X
```

**Cause**: Bitbake server has orphaned client connections.

**Solution**:
```bash
# Force kill all bitbake processes
pkill -9 bitbake
pkill -9 -f "bitbake-server"
sleep 2

# Remove lock files
rm -f ${YOCTO_WORK}/build/bitbake.lock
rm -f ${YOCTO_WORK}/build/bitbake.sock

# Restart
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```

---

### Issue 11: Missing Log Directory After Cleanup

**Symptom**:
```
FileNotFoundError: [Errno 2] No such file or directory: '.../tmp/log/eventlog/...'
```

**Cause**: Log directory removed during cleanup.

**Solution**:
```bash
mkdir -p ${YOCTO_WORK}/build/tmp/log/eventlog
```

---

### Quick Reference: Common Cleanup Commands

```bash
# Kill bitbake
pkill -9 bitbake; pkill -9 -f "bitbake-server"

# Clean specific recipe
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/<recipe-name>
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/<recipe-name>*

# Clean GCC completely
rm -rf ${YOCTO_WORK}/build/tmp/work/cortexa55-poky-linux/gcc
rm -rf ${YOCTO_WORK}/build/tmp/work-shared/gcc-13.4.0-r0
rm -rf ${YOCTO_WORK}/build/tmp/stamps/cortexa55-poky-linux/gcc*
rm -rf ${YOCTO_WORK}/build/sstate-cache/*gcc*

# Emergency disk cleanup
rm -rf ${YOCTO_WORK}/build/tmp/work/x86_64-linux/rust-native
rm -rf ${YOCTO_WORK}/build/tmp/work/x86_64-linux/cargo-native

# Restart build (resumes from cache)
cd ${YOCTO_WORK}
source poky/oe-init-build-env build
export MACHINE=rzv2h-evk
nohup bitbake core-image-weston > ${YOCTO_WORK}/build/build.log 2>&1 &
```