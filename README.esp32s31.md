# ESP32-S31 experimental build

`kas/esp32s31-scarthgap.yml` selects `esp32s31-dd`, the vendor's `esp-tiny`
distro and `esp-image-core`. It keeps meta-espressif separately pinned and
applies the checked-in Scarthgap compatibility patch from the DD BSP.
This is not an LmP/OSTree/OTA image.

## Verified result

The isolated CT101 build completed on 22 December 2026: all 2,445 image tasks
succeeded, with exit code 0 and `BUILD_VERIFIED`. The five retrieved images
passed independent SHA-256 checks:

| Image | Bytes | SHA-256 |
| --- | ---: | --- |
| s31_full_flash.bin | 13520896 | 65a3961d8bcafc7846192faa1474ce6bdcd55a6e1ac9ddde28b65269bd7e9d09 |
| rootfs.cramfs | 937984 | fd70544e24209c04206b83a3bb098cb8dea2326a0be2da83f5a69345d7392763 |
| xipImage | 3946124 | a622d25dc9c359ea2e48e51b8df574a0d6eac221251eeede16f19f108a77424e |
| fw_dynamic.bin | 133860 | 50484db01e53accf8d56e100db52b5961092b25bcf2632eaa8eb23f5e8ffb8c7 |
| u-boot.itb | 260520 | dfb3cb97b36350935951160646c39c57bb325b4f944fc03a3974dfcea4a41707 |

Exact source pins, kernel fragments/configuration, BusyBox configuration and
patch identity, kernel SPDX full licence text and the image licence manifest
were checked and retained with the build evidence. Images, full logs and local
build-orchestration receipts are retained outside Git; binaries are not vendored.

## Limits and remaining work

- No flashing or boot test has been performed. Runtime RAM use is unmeasured.
- The current Linux device tree exposes 16 MiB RAM. A roughly 13 MiB flash
  image does not establish that full LmP/OSTree/OTA fits or that 32 MiB variants
  are supported.
- The separate Foundries manifest and CI experiment branches are drafts, not
  a successful Foundries build or active factory configuration. Actual worker
  image/digest compatibility and an enforced job timeout must be confirmed
  before launch.
- Existing-platform regression/layer-adoption checks, Preloop review and
  required CI remain gates before promotion or shared factory changes.

Assisted-by: Briar
