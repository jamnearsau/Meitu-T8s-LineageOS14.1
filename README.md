# LineageOS 14.1 For Meitu T8s （非官方）

把 **LineageOS 14.1（Android 7.1.2）** 移植到 **美图 T8s（VictoriaS / MP1701，联发科 Helio X27 / MT6797X）** 的非官方版本。

A non-official LineageOS 14.1 (Android 7.1.2) port for the Meitu T8s (VictoriaS, MediaTek MT6797X).

- ！！！请不要给美图 T8 刷入本ROM ！！！本ROM只能用于 T8s ！！！
- **设备**：VictoriaS (Meitu T8s)
- **Android 版本**：7.1.2（LineageOS 14.1）
- **最新包**：V35，2026-12-10 构建 → 见 [Releases](../../releases)
- **ROM当前状态简介**：目前暂未解决插卡通话，GPS未测试，震动未测试（V35）

---


## 基于哪个源包

| 环节 | 说明 |
|---|---|
| **移植底包** | `lineage-14.1-20170812-UNOFFICIAL-nikel.zip` —— 红米 Note4（MTK版，代号 **nikel**）的 LineageOS 14.1 |
| **内核** | 原厂内核 `Linux 3.18.41`（aarch64），未重新编译；仅对 ramdisk 做了注入 |

**框架与系统应用来自 nikel 的 LOS 14.1，硬件相关的一切来自 T8s 原厂固件**

---

## 移植做了什么

原厂是 Android 7.1.1 + MTK 深度定制，让原厂私有栈在 AOSP 框架下跑起来：

- **显示**：T8s 的 `libgpu_aux` / `libgralloc_extra` 等私有库必须整体优先于 AOSP 同名库，否则 SurfaceFlinger 起不来（开机动画都出不来）
- **开机补齐脚本**：原厂把 nvram、TEE、modem、WMT（WiFi/蓝牙组合芯片）、GPS 等服务挂在只有加密机型才会触发的 init 触发器上，移植版用 `/system/bin/boot.sh` 按依赖顺序手工拉起，并全程落日志到 `/sdcard/meitu_boot.log`。
- **相机**：T8s 主摄是（`m12mo_yuv`，IMX230 传感器 + Milbeaut ISP），需要原厂相机 HAL 全套依赖 + MTK 私有扩展 `libmediandk.so` + 画质守护 `pq`，并处理 `/system/lib` 同名库遮蔽问题。
- **基带**：原厂用 `mtkrild`（监听 `mrild` 系列 socket）+ `rilproxy` 桥接到框架的 `rild`，还要等 modem 就绪、`gsm0710muxd` 建出 ptty 通道后才能起。
- **指纹**：依赖 TEE（`teei_daemon`），且这套 init 会拒绝没有 SELinux 域的服务，需要单独补 `seclabel`。
- **按键**：原厂 `.kl` 里有两个 AOSP 不认识的键名，一行非法会导致整份映射被弃用，导致七颗键全部失灵，构建时统一替换。
- **振动与传感器**：振动是 Immersion VibeOS 方案（`immvibed` + `/dev/tspdrv`），磁力计是 i2c 独立芯片 AF8133I，各有自己的 userspace 守护，缺一个就静默失效。
- **身份串**：`关于本机` 里不再显示 nikel，改为 VictoriaS。
- **ROM应用修改**：添加了Via浏览器、RE文件管理器、ES文件浏览器、Link2SD、谷歌拼音输入法等APP方便使用。卸载了FM收音机等无法使用的应用。

---

## 功能状态

以下为实测，可能并无法覆盖所有场景，可能存在有误。同时保存在仓库的 [`ROM功能情况.txt`](ROM功能情况.txt)。

| 功能 | 状态 |
|---|---|
| WiFi | ✅ 正常 |
| 蓝牙 | ✅ 正常 |
| 基带（IMEI / 基带版本） | ✅ 正常 |
| 手机信号 / 通话 | ⬜ 未测试 |
| 扬声器 / 耳机 / 媒体声音 | ✅ 正常 |
| MIC录音 | ✅ 正常 |
| 屏幕显示 / 亮度调节 | ✅ 正常 |
| 前 & 后摄像头画面 | ✅ 正常 |
| 前 & 后闪光灯开启 | ✅ 正常 |
| 拍照 | ✅ 正常 |
| 录像 | ❌ V36修复中 |
| 距离传感器 / 加速度 / 陀螺仪 | ✅ 正常 |
| 指南针（磁力计） | ✅ 正常 |
| GPS 定位 | ⬜ 未验证（HAL 已通） |
| OTG | ❌ 原厂硬件/设备树未实现 host，不支持 |
| 指纹 | ✅ 录入与解锁正常 |
| 按键映射 | ✅ 所有按键正常工作 |
| 振动 | ✅ 正常 |

---

## 刷入方法

1. 手机需已解锁 Bootloader 并刷入 **TWRP**。
2. 把ROM包拷到内置存储。
3. 进入TWRP → 双清 → 刷入ROM
   - 脚本会校验机型，非 `VictoriaS` / `T8s` / `MP1701` 会报错并中止。
   - 刷机前建议**先双清**（Data / Cache），升级同系列包可不双清。
4. 重启。首次开机会比平常久（3~5分钟）
5. 开机后如需排查调试，把 `/sdcard/meitu_boot.log` 拿出来分析就行（无需root）。

> 不要只单独刷 boot 分区，本机 boot 分区在 Android 运行时有写保护，改动请卡刷整包。

---

## 已知问题

- **插卡通话/移动数据未验证**。调试发现：`mtk-ril.so` 在 SIM 未就绪时会对空的运营商号做 `strcmp` 导致 `mtkrild` 崩溃，另外移植包缺少原厂的 4 条 RIL 属性——**本 V35 包内是未打补丁的 RIL 库**，插卡后可能仍显示"无服务"。该修复尚未随包发布，请以 Releases 的更新说明为准。
- **GPS** 只验证到 HAL/守护进程正常、能读到芯片版本，未做户外搜星验证。
- **OTG** 不支持：设备树里没有 `dr_mode`、没有 ID/CC 检测节点、VBUS 不对外供电，属原厂硬件层面未实现。
- 录指纹时建议**进入录入界面后，等两秒再按指纹开始录入**，按快了有可能触发home键切换回桌面。

---

## 版本记录

| 版本 | 日期 | 说明 |
|---|---|---|
| V36 | 2026-12-29 | RIL 空指针补丁、补齐原厂 RIL 属性（插卡"无服务"），修复了录像报错could not start meida recorder，can’t start video recording |
| V35 | 2026-12-10 | 修复振动（VibeOS HAL + `immvibed`）；修复指南针（`af7133ed`）；身份串改为 VictoriaS |

---

## 来源与声明

- 框架与系统应用基于 **LineageOS 14.1**（nikel，`lineage-14.1-20170812-UNOFFICIAL-nikel`），遵循其原始许可。
- 硬件相关二进制均提取自 **美图 T8s 原厂固件**，版权归原厂及其供应商所有，此处仅用于个人设备上的兼容性测试和开发测试。
- 本项目为个人移植作品，与美图、小米、LineageOS 官方均无关。
- 刷机有风险，请自行备份，并承担可能带来的设备损坏等后果。
