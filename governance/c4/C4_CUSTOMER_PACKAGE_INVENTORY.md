# C4 Customer Package Inventory Report — 2026-12-08

**Verdict:** `C4_CUSTOMER_PACKAGE_INVENTORY_PASS` （范围：`C4-CAND-20261208-01`）
**Package File:** `SYNTH-C4-CAND-20261208-01-MODBUS-RTU-0.2.0-dev.zip`
**SHA256:** `b85ea5447d6ded708bcea1de90aa6d137a0f7b80e36136a0a789db0407b60c44`
**Byte Size:** `82,854,060` bytes (82.85 MB)

> 本清单由 C3 交付包改为绑定 owner 批准的新候选 `C4-CAND-20261208-01`（Jovi item 109 事件 `e1274`：接受新构建、重新冻结包哈希、重新审核）。C3 原始包字节在所有本机磁盘与备份中均不存在，**不主张**与 C3 等价。
> 冻结记录：`AUTOMATION-20261208-07`（`C4-CANDIDATE-FREEZE-20261208-01.md`，SHA256 `8b409959…`）。
> 独立复核：`AUTOMATION-20261208-08` `REVIEW_PASS`（范围限定：包字节绑定；报告 SHA256 `4a23f701…`）。

---

## 1. 外部包（Outer Package）文件清单

| 文件路径 | 文件大小 (Bytes) | SHA256 (首8位) | 构件说明 |
|:---|:---:|:---:|:---|
| `MANIFEST.json` | 911 | `c57a3d2f...` | 确定性交付包清单元数据 |
| `build/installer/JoviModbusDiagnosticToolkit-0.2.0-dev-unsigned.exe` | 34,563,470 | `bc08cbdb...` | Windows 桌面安装向导程序（Inno Setup，未签名） |
| `build/JoviModbusDiagnosticToolkit-portable.zip` | 48,289,179 | `7d1c1003...` | 免安装便携版压缩包（解压即可运行） |

外层包为 `DETERMINISTIC_ZIP_V1`：固定时间戳（1980-01-01）、条目排序、`ZIP_STORED`、`create_system=0`、`external_attr=0644`；同一输入重复构建逐字节一致（-07 双跑、-08 独立重放均已验证）。

---

## 2. 内部便携包（Portable ZIP）关键内容核验

- **主程序：** `JoviModbusDiagnostic/JoviModbusDiagnostic.exe`（编译打包的独立 Windows 可执行程序，内置 PySide6 运行库与依赖动态库）。
- **规模：** 259 个 ZIP 条目（其中 238 个文件）。
- **运行环境要求：** 普通买家**无需**预装 Python，直接双击运行可执行文件即可启动 GUI 诊断工具。
- **源码情况：** 包内**不包含**未编译的 Python 源码工程（`src/` 目录），交付物为纯二进制分发版。
- **虚拟串口驱动：** 包内**不包含**第三方虚拟串口驱动（com0com）。
- **随包附带文档与许可：**
  - `LICENSE.txt`（Jovi 商业评估许可条款）
  - `THIRD_PARTY_NOTICES.md`（第三方开源声明）
  - `SBOM.cdx.json`（CycloneDX 软件物料清单）
  - `docs/product/USER_MANUAL.md`（用户使用手册）
  - `docs/product/COMPATIBILITY_MATRIX.md`（软硬件兼容矩阵）
  - `docs/product/QUICKSTART.md`（快速入门说明）
  - `docs/product/TROUBLESHOOTING.md`（故障排除手册）

---

## 3. 面向买家别名与映射 (Customer-Facing Alias Mapping)

为避免内部工程代号 `SYNTH-` 造成买家困惑，可使用面向买家友好的别名：
- **买家可见别名：** `JoviModbusDiagnosticToolkit-0.2.0-dev-Windows-x64.zip`
- **底层不可变 SHA256：** `b85ea5447d6ded708bcea1de90aa6d137a0f7b80e36136a0a789db0407b60c44`
- **映射关系：** 字节完全一致（100% Byte-for-Byte Identical）。

---

## 4. 与商品文案一致性审查结论

经核对，交付包内构件与已通过的合规商品文案一致：
- 宣称的 Windows 安装程序与便携版均在包内；
- 宣称的快速指南、用户手册与许可条款均在便携包内；
- 剔除了“买家需懂 Python”、“随包交付源码”、“随包附带虚拟串口驱动”等虚假文案；
- C3 listing claim 复核为 11/12 命中，`C3-CLAIM-007`（`modbus_test_run.log`）因证据日志不可得已从文案排除（REMOVE）；
- 最终裁决：`C4_CUSTOMER_PACKAGE_INVENTORY_PASS`（范围：`C4-CAND-20261208-01`）。
