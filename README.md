# firmware_oneplus_pad3pro

独立管理的 **OnePlus Pad 3 Pro（OPD2513 / Qualcomm SM8850P）** 硬件固件仓库，用于集中归档、校验并同步到远端编译机 `/home/ohctf/port_work/firmware_oneplus_pad3pro`，避免二进制固件散落在临时目录或混入代码仓库。

## 目录结构

- `vendor_firmware/`：提取自原厂 `/vendor/firmware`（含 Adreno 840 GPU 固件、Camera `CAMERA_ICP*` 固件、触控/音频/外设固件等，共 97 个文件）。
- `SHA256SUMS`：全部固件文件的 SHA-256 校验清单（可在 `vendor_firmware/` 下执行 `sha256sum -c ../SHA256SUMS` 验证完整性）。

## 使用方式

- 通过 `port_infra/scripts/sync_to_remote.sh` 同步至远端 `/home/ohctf/port_work/firmware_oneplus_pad3pro`。
- 打包脚本 `port_infra/scripts/pack_pad3pro_images.sh` 会自动从此仓库将固件注入临时 `vendor.img` 的 `/vendor/firmware/`，不污染上游 OHOS 源码仓。
