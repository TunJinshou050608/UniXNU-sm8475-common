# UniXNU-sm8475-common

Shared **Qualcomm SM8475 (Snapdragon 8+ Gen 1 / Cape)** SoC support repository for [UniXNU](https://github.com/UniXNU/UniXNU) Format 2 device repositories (e.g. [UniXNU-liuqin](https://github.com/TunJinshou050608/UniXNU-liuqin)).

## Layout

| Path | Contents |
|---|---|
| `soc.toml` | Format 2 SoC metadata and default component selection |
| `configs/sm8475.config` | Shared SM8475 kernel configuration fragment |
| `dts/sm8475.dtsi` | Shared SM8475 CPU, PSCI, timer, TLMM, GICv3, UFS, and PCIe0 DTS definitions |
| `patches/xnu-12377/series` | Shared SM8475 patch series targeting `xnu-12377` (`macos-27.3-26C5035r` / iPadOS 27) |
| `patches/xnu/series` | Compatibility placeholder for legacy XNU patch lookup |

## Provenance

- Initial SM8475 DTS/config baseline seeded from [AGXMX666/UniXNU-pong](https://github.com/AGXMX666/UniXNU-pong) (`migration/format2/soc-seed`) and cross-referenced against [yzddmr6/linux-sm8450-liuqin](https://github.com/yzddmr6/linux-sm8450-liuqin) (`arch/arm64/boot/dts/qcom/sm8475.dtsi`).
- Repository layout follows [UniXNU/UniXNU-sm8550-common](https://github.com/UniXNU/UniXNU-sm8550-common).
