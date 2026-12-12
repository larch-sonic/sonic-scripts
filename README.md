# sonic-scripts

Build scripts for SONiC images targeting Larch Networks / Marvell Prestera platforms.

---

## 1. Build Using Script

### Usage

```
./sonic_build_script.sh -b <branch> -p <platform> -a <arch>
   [-c <sonic-buildimage_commit>]
   [--patch_script <http or full_local path_of_patch_script>]
   [--url <sonic-buildimage_url>]
   [--SAI <url full path to mrvllibsai_*.deb>]
   [-s] [-r] [--mark_no_del_ws] [--no-cache]
   [--admin_password <password>] [--other_build_options <sonic_build_options>]
   [--verify_patches] [--clean_dockers] [--clean_ws]
```

### Options

| Flag | Description |
|------|-------------|
| `-b <branch>` | Original branch in the sonic-buildimage repository |
| `-p <platform>` | Switch ASIC type (`marvell-prestera`, `marvell-larch-sim`) |
| `-a <arch>` | Device/board CPU architecture (`arm64` or `amd64`) |
| `-c <commit>` | Checkout specific commit ID |
| `-C` | Clone, patch, run `make configure`, then exit before full make (for inspection) |
| `-s` | Build docker saiserver v2 |
| `-r` | Enable `ENABLE_SYNCD_RPC=y` |
| `--patch_script <path>` | HTTP URL or local path to the patch script |
| `--url <url>` | Custom sonic-buildimage git URL |
| `--SAI <url>` | Full URL path to `mrvllibsai_*.deb` |
| `--no-cache` | Build without any pre-cache |
| `--mark_no_del_ws` | Do not cleanup workspace during cleanup |
| `--admin_password <pw>` | Set admin password |
| `--other_build_options <opts>` | Additional sonic build options |
| `--verify_patches` | Apply patches only (don't compile); abort on failure |
| `--clean_dockers` | Clean up build dockers |
| `--clean_ws` | Clean up old workspaces |

> **Tip:** Set `export DEVEL=y` to ignore patch apply failures and continue.

### Examples

**ARM64 hardware build (Marvell Prestera):**

```bash
./sonic_build_script.sh -b 202511 -p marvell-prestera -a arm64 \
  -c d7aa7e9c120ff00d9838f9f3b706bee3b1bbe2bb \
  --patch_script https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/larch_sonic_patch_script.sh \
  --other_build_options "SONIC_BUILD_JOBS=8"
```

**ARM64 hardware build, SONiC 202611 (Marvell Prestera):**

The 202611 patch set lives on the `202611` branch of this repository (`files/202611`); use the
patch script from that branch. It is upstream `202611` plus the Larch arm64 platforms
(same content as sonic-net/sonic-buildimage PR #30712) plus the stock Marvell SAI
(`mrvllibsai_1.18.1-11`, resolved by `platform/marvell-prestera/sai.mk`). The Marvell SAI is built
against the SAI 1.18 headers, so the sairedis submodule is pinned back to the 1.18 headers
(`0004`, upstream issue sonic-net/sonic-buildimage#30704); drop that patch once Marvell publishes a
SAI built against 1.19.

```bash
./sonic_build_script.sh -b 202611 -p marvell-prestera -a arm64 \
  -c f972e80debca1650cba1e878c4a3616bcfb0fcdd \
  --patch_script https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/202611/larch_sonic_patch_script.sh
```

Covered platforms (15, `device/larch/arm64-larch_*`): canisminor, cn9130-eps6800-r0, ln1524g4mg-6xgf,
ln1524g-4xgf-v6, ln3516xgf-4z, ln3524xgf-6z-v1, ln3548xgf-6z-v1, ln3548xgf-6z-v5, ln3604g, ln3612y2zt,
ln3804gf-4xgf, ln3804gf-8xgf, ln3824g, ln4332z-v1, ln4348y-8z-v1.
Not in this set: x86 boards, larch-sim, Teralynx, the PDDF boards (ln3848g, ln4332z1-l), the development
boards (cn9130-dm8218f, cn9131-ext-98cx), the Larch SAI and the Larch kernel DTS/eMMC patches.
Port aliases follow the upstream `etpN` convention (the 202511 set uses the old `*GigE` names).

**ARM64 hardware build, SONiC 202411 (Marvell Prestera):**

The 202411 patch set lives on the `202411` branch of this repository; use the
patch script from that branch together with the matching base commit:

```bash
./sonic_build_script.sh -b 202411 -p marvell -a arm64 \
  -c ca25dc6d13365edca78f5008b7167aa7cd8e673c \
  --patch_script https://github.com/larch-sonic/sonic-scripts/raw/202411/larch_sonic_patch_script.sh \
  -r --other_build_options "SONIC_BUILD_JOBS=8"
```

See the `202411` branch README for details.

**AMD64 simulation build (Larch SIM):**

```bash
./sonic_build_script.sh -b 202511 -p marvell-larch-sim -a amd64 \
  --patch_script https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/larch_sonic_patch_script.sh \
  --other_build_options "SONIC_BUILD_JOBS=8"
```

---

## 2. Build Manually

### Prerequisites

1. Clone the sonic-buildimage repository:

   ```bash
   git clone git@github.com:larch-sonic/sonic-buildimage.git -b 202511
   cd sonic-buildimage
   ```

2. Checkout the stable commit:

   ```bash
   git checkout d7aa7e9c120ff00d9838f9f3b706bee3b1bbe2bb
   ```

3. Get the patch script:

   ```bash
   wget --timeout=2 -c https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/larch_sonic_patch_script.sh
   chmod +x larch_sonic_patch_script.sh
   ```

### Build Targets

#### ARM64

```bash
bash larch_sonic_patch_script.sh --branch 202511 --platform marvell --arch arm64 \
  --url https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/

make configure NOBUSTER=1 NOBULLSEYE=1 PLATFORM=marvell-prestera PLATFORM_ARCH=arm64

make SONIC_BUILD_JOBS=8 NOBUSTER=1 NOBULLSEYE=1 SONIC_DPKG_CACHE_METHOD=rwcache \
  target/sonic-marvell-arm64.bin
```

#### AMD64

```bash
bash larch_sonic_patch_script.sh --branch 202511 --platform marvell --arch amd64 \
  --url https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/

make configure NOBUSTER=1 NOBULLSEYE=1 PLATFORM=marvell-prestera PLATFORM_ARCH=amd64

make SONIC_BUILD_JOBS=8 NOBUSTER=1 NOBULLSEYE=1 SONIC_DPKG_CACHE_METHOD=rwcache \
  target/sonic-marvell.bin
```

#### AMD64 Simulation (QEMU)

```bash
bash larch_sonic_patch_script.sh --branch 202511 --platform marvell-larch-sim --arch amd64 \
  --url https://github.com/larch-sonic/sonic-scripts/raw/refs/heads/main/

make configure NOBUSTER=1 NOBULLSEYE=1 PLATFORM=marvell-larch-sim PLATFORM_ARCH=amd64

make SONIC_BUILD_JOBS=8 NOBUSTER=1 NOBULLSEYE=1 SONIC_DPKG_CACHE_METHOD=rwcache \
  target/sonic-vs.img.gz
```






