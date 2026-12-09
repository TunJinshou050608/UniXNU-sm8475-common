# AGENTS.md — `UniXNU-sm8475-common` 作业规范

本仓库为高通 **SM8475（Snapdragon 8+ Gen 1）** UniXNU Format 2 共享 SoC 模块，由设备仓 `TunJinshou050608/UniXNU-liuqin` 通过 `feeds.toml` 引用。

## 开工前必读

1. 完整工程纪律、7 级状态词、隐私红线与低流量约束以 `UniXNU-liuqin/AGENTS.md`、`docs/status.md` 与 `docs/tech-debt.md` 为准（单一出处，此处不重复）。
2. 本仓库只存放 **SoC 级共享内容**：
   - `soc.toml`、`configs/sm8475.config`、`dts/sm8475.dtsi`
   - `patches/xnu-12377/`（SM8475 通用内核补丁）
   - 后续 SM8475 通用 `kits/`
3. **禁止将板级内容放进本仓库**：屏幕面板参数（CSOT/TM）、板级内存映射、板级按键/触控/键盘/背光引脚与 `liuqinPkg` UEFI 配置一律留在设备仓 `UniXNU-liuqin`。
4. **改完本仓库后必须同步设备仓**：推送新提交后，务必更新 `UniXNU-liuqin/feeds.toml` 中锁定的 `rev`，并在 Linux VM 跑通 `dtc` + `unixnu status --json` 校验。
