# libopenblt TypeScript 实现与上游 C 参考的业务逻辑审计报告

- **审计基准**：子模块 `openblt/` @ `e34dd69`（feaser/openblt，LibOpenBLT v1.06.00）
- **被审代码**：`src/` 全部 14 个文件 + `__tests__/`（91 个测试，审计时全绿）
- **审计方式**：5 个并行子代理逐行对照 C↔TS，全部 P0/P1 发现经会话主审二次核验（读源码钉死），关键等价性（CRC/AES/段算法）有实跑或数学论证
- **结论速览**：**无 P0（协议字节流损坏级）差异**。4 项 P1、12 项 P2、11 项 P3/备注。核心协议路径（Modbus RTU 帧/CRC、XCP 命令状态机、段管理、AES、PGM seed/key）与 C 逐行等价，整体是忠实移植。

---

## 1. 基线核对结论（已核实）

| 项 | C 参考（e34dd69） | TS | 结论 |
|---|---|---|---|
| `BLT_VERSION_NUMBER` | `10600`（openblt.c:55） | `10500`（openblt.ts:52） | **字面量落后一版**。已验证 1.05.00→HEAD 之间 LibOpenBLT 业务代码零变更（仅版本号 + python 绑定），协议对照不受影响 |
| Station ID（destinationAddr） | 可配置（xcptpmbrtu.h settings） | 存在（xcptpmbrtu.ts:179） | 已同步 |
| info table API（CheckInfoTable 等） | 存在 | 存在 | 主路径已实现 |
| Transport 裁剪 | RS232/CAN/USB/NET/MBRTU | 仅 MBRTU | 有意裁剪，合理 |

---

## 2. P1 级发现（4 项，全部经二次核验）

### P1-1 不支持的波特率被静默降级为 9600
- **C**：`xcptpmbrtu.c:210-227` 仅允许 {9600,19200,38400,57600,115200}，否则 `Connect` 返回 false
- **TS**：`xcptpmbrtu.ts:235` 直接 `mapBaudrate()`，`xcptpmbrtu.ts:383-384` default 分支静默返回 `BR9600`；`connect()` 无支持集校验
- **影响**：传 250000/500000 等真实 bootloader 常用波特率时，C 明确失败，TS 以 9600 打开后帧错位、"看似连接成功"，排障成本高
- **建议**：`connect()` 前置校验支持集，越界即 throw / 返回 false，删除静默 default

### P1-2 SREC 加载对行首空白的容忍度不同
- **C**：`srecparser.c:156/227` 仅 `line[strcspn(line,"\n\r")]='\0'`，不 trim；前导空格 → `line[0]!='S'` → UNSUPPORTED，该数据行**被静默跳过**
- **TS**：`srecparser.ts:138/154` `rawLine.trim()` 后正常解析入段
- **影响**：内容相同但带前导空白的 SREC，两侧刷写结果不同（TS 多出 C 丢弃的数据）
- **建议**：忠实移植则去掉 trim（改为仅剥 `\r`），或明确声明这是 TS 有意扩展并加测试锁定

### P1-3 0 段时 SaveToFile 语义相反
- **C**：`srecparser.c:298` `FirmwareGetSegmentCount()>0` 为前置条件，否则返回 false、不写文件
- **TS**：`srecparser.ts:180-224` 无段数检查，空段仍产出 `S0…+S9…` 内容
- **影响**：调用方对"保存成功"的判定不一致；TS 产物可"成功保存却什么都没存"
- **建议**：`firmwareSaveToFile`/`srecSaveToFile` 段数为 0 时返回 `null`（或抛错），与 C 失败语义对齐

### P1-4 CHECK 交换失败与"目标判定不通过"混报为 34
- **C**：`xcploader.c:837-849` CHECK **交换失败** → `result=false` → `session.c:236-239` 强制 `*okay=false` 并返回 false → `openblt.c:443-450` 返回 **1（GENERIC）**；仅"交换成功但目标判定不通过"（`result=true, okay=false`）才返回 **34（SESSION_INFO_TABLE）**
- **TS**：`xcploader.ts:1046-1060` `sendCmdItCidCheck()` 把异常/ERR 响应/判定失败统一折叠为 `false`，`xcploader.ts:529-531` 一律 `{supported:true, okay:checkResult}` → `openblt.ts:242` 全部报 **34**
- **影响**：通信故障（超时/ERR）被误分类为"目标要求中止刷写"。C 侧语义这两者可区分（1=通信问题可重试，34=目标明确拒绝）
- **注**：子代理原报的"segment 未找到/DOWNLOAD 失败 C 返回 34"经核验**不成立**（C 同样返回 1，TS 已一致）；此为修正后的最窄差异
- **建议**：交换失败抛异常（由 `bltSessionCheckInfoTable` 的 catch 转为 1），仅 `res.data[2]===0` 的明确判定才返回 `okay:false`

### 附：严重级归并说明
`UtilFileExtractFilename` 缺失（S0 头写入了含路径文件名，util 代理报 P1 / firmware 代理报 P2）：S0 非数据记录、不入固件段、C 侧无任何按 S0 校验的逻辑，**归并为 P2**。

---

## 3. P2 级发现（12 项）

| # | 发现 | C 证据 | TS 证据 | 影响 |
|---|---|---|---|---|
| 1 | S3 32 位地址 ≥0x80000000 时 `<<` 符号溢出为负 | srecparser.c:546-552（uint32） | srecparser.ts:110-113 | 段 base 为负，破坏排序/合并/查找；地址 <0x80000000 不受影响 |
| 2 | Intel HEX 保存跨 64KB 页边界不更新 ELA（**扩展自身缺陷**） | 无（C 无 hex） | hexparser.ts:115/131 | 生成的 .hex 重载地址错误，违反 Intel HEX 规范 |
| 3 | `UtilFileExtractFilename` 缺失，S0 写入原始路径 | util.c:202-253 + srecparser.c:363 | srecparser.ts:184-186 | S0 元数据不同（仅元数据） |
| 4 | 库版本字面量 10500 vs 10600 | openblt.c:55 | openblt.ts:52-55 | 版本上报落后一版 |
| 5 | 传输错误信令：C 返回 false，TS 抛异常 | xcploader.h:78-79、xcptpmbrtu.c:441 等 | xcptpmbrtu.ts:319/331/344/351/355 | 边界契约不同；上层已 try/catch 兜底，最终失败语义一致 |
| 6 | 写失败返回"成功的空包"而非失败 | xcptpmbrtu.c:436-447 | xcptpmbrtu.ts:300-303 | 依赖上层 `len===0` 检查兜底，契约与 C 相反 |
| 7 | `disconnect()` 仅在 `connected_` 时关串口 | xcptpmbrtu.c:332-336（无条件关） | xcptpmbrtu.ts:273-278 | 异常序列下句柄泄漏 |
| 8 | `bltSessionReadData` 是唯一失败抛异常的门面（C 返回 1） | openblt.c:400-420 | openblt.ts:224-230 | 错误码契约破裂（其余门面均正确 catch→1） |
| 9 | AES 门面：非法输入 throw 而非错误码；key 强制 32 字节（C 不校验） | util.c:267-333（静默 false；aes256_init 固定拷 32） | util.ts:121-151、openblt.ts:383-392 | 防御性收窄，合法输入等价；错误路径契约不同 |
| 10 | `bltFirmwareInit` 形参形态（parser 对象 vs `BLT_FIRMWARE_PARSER_SRECORD` 枚举），未导出该常量；`GetSegment` 出参形态 | openblt.h:252、openblt.c:488-502 | openblt.ts:256-258/288-294、index.ts | API 形态差异，功能可达但调用方式不能 1:1 平移 |
| 11 | 直接使用 `XcpLoader`（绕过门面）时 `init` 不调 `transport.init` | xcploader.c:225-229（总是 Init） | xcploader.ts:209-213 | 库内部/测试路径语义差；门面路径无影响 |
| 12 | `getLineType` 对 S4/S5/S6 返回数值而非 UNSUPPORTED | srecparser.c:602-625 | srecparser.ts:49-50 | 当前主流程不受影响，语义隐患 |

**文档级 P2**：GET_STATUS "残留 CONNECT 重收"依赖 transport "`len=0` 只收不发" 的隐式契约（C 侧 xcploader.c:1178 有显式注释，TS 的 `XcpTransport` 接口未声明）——建议在 `xcploader-types.ts` 接口注释中写明该契约。

---

## 4. P3 级 / 备注（11 项）

1. **PROGRAM_START 失败路径**：C（xcploader.c:1526-1534）失败时仍读未初始化 `resPacket.data[3]`（C 自身 UB）；TS 仅成功分支更新——**TS 修复了 C 的 UB**，非缺陷
2. **PROGRAM_RESET 置位时机**：C 由 `XcpLoaderStop` 统一清 `xcpConnected`，TS 在命令内部提前置 false，终态一致
3. **TS 超上游扩展**：`SYNCH/GET_ID/SHORT_UPLOAD/BUILD_CHECKSUM/DOWNLOAD` 命令常量与 `buildChecksum()`（C xcploader.c:48-60 只有 13 个命令）——无副作用，但超出"忠实移植"面
4. **tXcpLoaderSettings TS 接口缺 `transport/transportSettings` 字段**（功能用鸭子类型补救，类型层缺失）
5. **seedKeyFile(.so) → seedKeyAlgorithm(对象注入)**：合理适配（TS 无法 dlsym）；C 未加载库返回 false，TS 默认启用注入算法
6. **时间语义**：C `uint32_t` ms 回绕（49.7 天）/ `UtilTimeDelayMs(uint16_t)` 上限；TS `Date.now()` 无回绕、delay 无上限
7. **parity/stopbits 非法值**：C default→EVEN 兜底，TS 原值透传
8. **`xcpTpMbRtuBuildFrame` 无 >255 防护**（上层已按 maxCto 截断，导出函数独立使用才有风险）
9. **行长硬限缺失**：C `line[516]/data[252]`（fgets 截断），TS 无界（合法输入不受影响）
10. **串口阻塞语义**：C `VMIN=0,VTIME=1`（每次 read 最多阻塞 100ms），TS async 快速轮询——帧解析正确性不受影响，仅时序颗粒度不同
11. **firmware 文件 I/O → content 字符串改型**（去文件系统化设计，`FileIsSrec` 两侧均不存在；hexparser 为纯**扩展**，非上游移植，且未被 `firmwareLoadFromFile` 路由——对 .hex 的支持需调用方显式选 parser）

### 审计前提修正（简报假设与实际 C 不符的部分）
- C `xcpprotect.c` 只是 seed/key **动态库加载器**（dlopen 转发），无文件级 AES 加密功能；AES 只存在于 `util.c` 的裸 ECB API
- SeedNKey **只有一种算法**（PGM 逐字节减 1），无算法集合，TS 无缺失
- C `session.c` 是薄分发壳（8 个转发函数 + 函数指针表），**无独立状态机**；状态机即 `xcploader.c` 的 `xcpConnected + xcpSettings`，TS 已等价复刻
- 该版本 C 无 `FirmwareGetData/SetData`、无 `FIRMWARE_TOTAL_SEGMENTS_MAX`、无 `FileIsSrec`

---

## 5. 已验证等价的关键路径（正面确认）

| 领域 | 验证方式 | 结论 |
|---|---|---|
| Modbus RTU 帧结构 `[addr][FC=109][len][data][CRClo][CRChi]` | 逐项对照 | 一致 |
| CRC16/MODBUS（hi/lo 表驱动，0xA001/0xFFFF） | 表逐项全等 + `"123456789"→0x4B37`、`[01 04]→0xE301` 等向量**双实现实跑** | 等价 |
| T3.5 公式（≤19200：`ceil(38500/baud)+1`） | 整数除法恒等式论证 | 等价 |
| 接收状态机（单 deadline 两阶段、头校验、CRC 顺序、响应切片偏移 3） | 逐行对照 | 一致 |
| CONNECT 重试=5、T1~T7 超时默认值、各命令超时选择 | 逐项比对 | 一致 |
| XCP 命令封包/解包（PROGRAM_MAX 分支、分段算法、seed/key 多段解锁、stop 序列） | 逐行对照 | 一致 |
| 段管理（升序存储、严格相等合并、RemoveData 四分支分裂） | 手工构造输入对照 | 等价 |
| SREC 校验和（`~sum&0xff`）、预验证整体拒绝、S1/S2/S3/S7/8/9 | 对照 | 等价 |
| AES-256-ECB（@noble/ciphers，disablePadding）× aes256.c | 标准向量（全零→`dc95c078…`）+ 算法审查 | 数学等价 |
| CRC16(0x8005)/CRC32（同源查找表） | 表逐项一致 + 校验值 0xFEE8/0x89A1897F | 等价 |
| PGM seed/key 减 1（含 0→0xFF 回绕）、非 PGM 拒绝 | 对照 | 等价 |
| info table 33 路径（tableLen=0）及各失败路径→1 映射 | 全路径 trace | 一致 |

---

## 6. 测试覆盖缺口（合并后的高优先项）

1. **CRC 无具体期望值断言**——当前 `xcptpmbrtu.test.ts` 只断言"16 位/确定性"，CRC 写错测试也全绿。最优先补：`[0x01,0x04]→0xE301`、`"123456789"→0x4B37`
2. **`checkInfoTable` 零单测**——1/33/34 三态映射（含上面 P1-4 的交换失败路径）均未验证
3. 解锁多段 seed/key（`mode=1` 续段）、`XcpLoader.readData` UPLOAD 分段、`writeData` 的 PROGRAM/PROGRAM_MAX 两条分支
4. 写失败路径、不支持波特率、`len=0` flush（只收不发，被 `xcploader.ts:649` 依赖）、T3.5 低波特率分支、connect 失败清理
5. 0 段 save、前导空白加载、S3 高地址符号溢出、hex 跨 64KB 页——4 个 P1/P2 无回归测试
6. stale-CONNECT 重收、t1~t7 超时值断言、AES `len=0` 成功路径、非零 key 向量

---

## 7. 修复优先级建议

| 优先级 | 项 | 工作量 |
|---|---|---|
| 1 | P1-1 波特率校验、P1-4 CHECK 三态区分 | 小（各 ~10 行） |
| 2 | P1-2/P1-3 解析器容错语义对齐（先决策"忠实"还是"增强"，见 §8） | 小 |
| 3 | P2 #1 符号溢出（`address >>> 0` 或 `(a<<8)>>>0`）、#6/#7 写失败/disconnect 清理 | 小 |
| 4 | P2 #3 UtilFileExtractFilename、#4 版本字面量同步 | 小 |
| 5 | CRC/分段/解锁等测试补齐（§6） | 中 |
| 6 | 接口契约文档（空包语义、throw-vs-错误码总线约定） | 小 |

---

## 8. 需要决策的问题（实施前讨论）

P1-2（trim 容忍）、P1-3（0 段 save）以及 P2 #9（key 长度强制）本质是同一个问题：**"忠实移植"的边界**。两个方向：

- **A. 严格对齐 C**（含 C 的 quirks）：可预期地与 BootCommander 行为逐位一致，适合"对照测试"策略（拿真实 C 输出做黄金文件）
- **B. 保留 TS 改进**（trim、防御性校验、异常信令），但要在接口文档显式声明偏离点，并配测试锁定

当前代码是两者的混合（多数路径忠实、少数路径悄悄偏离）——这正是本次审计暴露的主要风险：**没有一处集中声明"哪里故意不同"**。建议先定基调，再逐项修。