# C4 Manual Delivery Transport Specification — 2026-09-05（2026-12-09 修订）

**Status:** `C4_MANUAL_DELIVERY_TRANSPORT_FROZEN`（scope: `CANDIDATE_C4-CAND-20261208-01`）  
**Transport Type:** `HUMAN_CONTROLLED_ONE_TO_ONE`  
**Automated Send:** `false` (100% 人工受控发送)

修订说明（2026-12-09，任务 `AUTOMATION-20261209-01`）：按 Jovi item 109 决断 `e1356`（批准开分支+PR），本文件由 C3 绑定切换到冻结候选 `C4-CAND-20261208-01`；C3 原绑定保留于 §2，不主张字节相等（C3 原件不可得）。本次仅更新仓库文件；**合并未批准**。

---

## 1. 交付物规格与买家可见别名映射

- **冻结候选：** `C4-CAND-20261208-01`（源修订 `25ef1538…`；冻结记录 -07，独立复核 -08 `REVIEW_PASS`，范围限定包字节）
- **不可变底层构建包：** `SYNTH-C4-CAND-20261208-01-MODBUS-RTU-0.2.0-dev.zip`
- **底层 SHA256：** `b85ea5447d6ded708bcea1de90aa6d137a0f7b80e36136a0a789db0407b60c44`
- **字节大小：** `82,854,060` 字节
- **面向买家规范别名：** `JoviModbusDiagnosticToolkit-0.2.0-dev-Windows-x64.zip`
- **映射关系：** 别名文件与底层交付包逐字节严格一致（Byte-for-byte identical）。
- **内层组件（审计值）：** installer `bc08cbdb…`（34,563,470 B，NotSigned）；portable `7d1c1003…`（48,289,179 B）；MANIFEST `c57a3d2f…`（911 B）。

---

## 2. 已被替代的 C3 绑定（保留记录）

- C3 交付包：`SYNTH-C3-MODBUS-RTU-0.2.0-dev.zip`
- SHA256：`4bd5703ae80fcea9c1dcf7d5d1ea2a02fe282a5cf6ef3f04a2c9703db5188e59`
- 字节大小：`82,853,839`
- 说明：C3 原件本机不可得；新候选取代该绑定（`e1274`、`e1356`），**不主张**与 C3 字节相等。

---

## 3. 交付流程标准规程

1. **付款核验**：买家在闲鱼平台完成支付后，Jovi 手工核验收款事实。
2. **凭据准备**：系统登记脱敏 `pilot_order_id`，准备对应的交付包。
3. **安全网盘/受控下载生成**：Jovi 生成带访问提取码或有效期（默认 7 天）的受控下载链接。
4. **私聊发送与校验引导**：Jovi 在闲鱼私聊发送下载链接、提取码以及官方 SHA256 完整性摘要。
5. **完整性校验命令**：提供 Windows 原生校验指令：
   ```powershell
   certutil -hashfile JoviModbusDiagnosticToolkit-0.2.0-dev-Windows-x64.zip SHA256
   ```
6. **收货与评价**：买家确认校验码无误并解压测试后，引导买家点击确认收货。

---

修订：2026-12-09 · `AUTOMATION-20261209-01`（Jovi item 109 `e1356` 批准开分支+PR；合并未批准；六真实开关保持 false）
