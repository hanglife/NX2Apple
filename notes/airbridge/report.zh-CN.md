# Windows 向 iPhone 传游戏数据，USB 和 Wi‑Fi 哪个更快

2026-12-18 · Windows 11 · Dell Pro 16 PC16250 · iPhone 16 Pro · NX2Apple 共享文稿

**当前设备组合首选 Wi‑Fi。** 在同一份 4,303,356,031 字节的随机文件上，Wi‑Fi 全程用时 82.58 秒，原装随附线的 USB 2.0 用时 189.90 秒。前者节约 107.32 秒，约 56.5%。如果只为这台 iPhone 购买数据线，建议选明确标注 **USB 10Gbps** 的 USB-C 对 USB-C 线。

[下载离线交互报告](report.zh-CN.html) · [每秒数据](seconds.csv) · [各次测试汇总](runs.csv) · [单独查看曲线](write-speed.svg)

## 速率曲线

![4.30 GB 真实速率曲线](write-speed.svg)

每个点是写入开始后一个完整秒内收到确认的字节数，按十进制 MB/s 计。两次传输依次执行。无线先完成，后面的时间段没有无线样本。末尾不足一秒的数据计入整体速度，在 CSV 中保留，不用于曲线及分位数。

- USB 的低速集中在第 11 至 40 秒，这 30 秒平均只有 **2.69 MB/s**。第 51 至 180 秒恢复到 28.67 MB/s。没有记录到足以判定原因的总线错误、温度或磁盘数据，不能把这段变化归因于线材、网络或手机温控。
- Wi‑Fi 在大文件测试的完整秒内，最低 31.46 MB/s，中位数 57.67 MB/s。电脑 WLAN 的发送计数增加了约 4.32 GB。网卡计数还包含少量其他流量。
- 两种方式各完成 4 次、校验通过 4 次。1 GiB 三轮中 USB 波动更小，4.30 GB 这一轮 Wi‑Fi 既更快也更平稳。样本不能代表长期掉线率。

## 全部 8 次记录

总时长、写入时长单位为秒，平均写入、全程均速和分位数单位为 MB/s。间隔指相邻写入确认之间的最大间隔，含写入开始到首次确认。精确值保留在 CSV 中。

| 编号 | 大小 | 总时长 | 写入 | 平均写入 | 全程均速 | P10 | P50 | P90 | CV % | 最大间隔 ms |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| usb1 | 1 GiB | 39.14 | 37.12 | 28.93 | 27.44 | 27.26 | 29.36 | 30.41 | 3.32 | 102.71 |
| wifi1 | 1 GiB | 20.23 | 17.23 | 62.33 | 53.09 | 56.62 | 62.91 | 67.11 | 6.74 | 79.81 |
| usb2 | 1 GiB | 38.74 | 36.77 | 29.20 | 27.72 | 27.26 | 29.36 | 30.41 | 3.50 | 66.32 |
| wifi2 | 1 GiB | 19.36 | 16.32 | 65.81 | 55.47 | 62.91 | 66.58 | 70.78 | 9.70 | 107.22 |
| usb3 | 1 GiB | 38.88 | 36.95 | 29.06 | 27.61 | 27.26 | 29.36 | 30.41 | 4.67 | 61.21 |
| wifi3 | 1 GiB | 20.41 | 17.44 | 61.58 | 52.61 | 53.48 | 61.87 | 66.48 | 8.88 | 84.05 |
| usb4 | 4.30 GB | 189.90 | 185.96 | 23.14 | 22.66 | 3.15 | 28.31 | 30.41 | 44.27 | 1259.45 |
| wifi4 | 4.30 GB | 82.58 | 77.31 | 55.66 | 52.11 | 47.19 | 57.67 | 62.91 | 11.91 | 171.57 |

平均写入用文件大小除以写入循环耗时。全程均速计入连接目标 App、检查、写入、校验与提交，不含初次发现设备、制作测试数据和额外回读。P10 是完整秒中约一成样本低于的速度。P50 为中位数。P90 对应较快的一成。CV 是每秒速率的总体标准差除以均值，越小表示波动越小。吞吐波动与文件损坏、连接失败是不同指标。

### 上一轮对照

上一轮只记录了汇总。1 GiB 的 USB 为 30.76 MB/s、36.84 秒，Wi‑Fi 为 67.05 MB/s、18.99 秒。4.30 GB 的 USB 为 28.92 MB/s、152.82 秒，Wi‑Fi 为 52.14 MB/s、87.97 秒。该轮未保留逐秒数据，不用均值补画曲线。上一轮还验证了 1 GiB 文件从 USB 暂停于 68 MiB 后，Wi‑Fi 校验断点并补传剩余 956 MiB。相同文件重复发送会跳过。

## Thunderbolt 4 插口为什么仍是 USB 2.0

[Dell 的 PC16250 规格](https://www.dell.com/en-us/shop/laptop-computers/spd/dellpro16laptoppc16250/pc16250_reg_01)列出 40 Gbps 的 Thunderbolt 4 端口。[Apple 的 USB-C 说明](https://support.apple.com/zh-cn/105099)明确给出两个条件，iPhone 16 Pro 支持最高 10 Gbps 的 USB 3.2 第二代，随附充电线的数据能力为 USB 2。插头形状相同不代表内部高速线对相同。链路只能使用电脑、线缆、手机和中间设备共同支持的模式。Windows 对本次 Apple 设备端口的查询结果是 High Speed，即 USB 2.0。此查询能确定协商结果，无法识别线缆品牌。

下表采用 [USB-IF 性能命名](https://www.usb.org/sites/default/files/usb_data_performance_language_usage_guidelines_jan_2024.pdf)。换算按 8 bit = 1 Byte，表中的上限没有扣除编码、协议、校验或存储开销。高规格线需明确支持对应的 USB 3 回退模式。

| 线材标称能力 | 常见标识 | 线材标称折算 MB/s | 本机与手机共同理论上限 MB/s | 文件传输证据 |
|---|---|---:|---:|---|
| 480 Mbps | USB 2.0 High Speed | 60 | 60 | 本轮 23.14 至 29.20 MB/s |
| 5 Gbps | USB 3.0、3.1 Gen 1、3.2 Gen 1×1 | 625 | 625 | 未换线测量 |
| **10 Gbps** | **USB 3.1 Gen 2、3.2 Gen 2×1** | **1,250** | **1,250** | 已覆盖手机上限，推荐 |
| 20 Gbps | USB 3.2 Gen 2×2 或 USB4 20Gbps | 2,500 | 1,250 | 手机不支持更高档协商 |
| 40 Gbps | USB4 40Gbps 或 Thunderbolt 4 | 5,000 | 1,250 | 仅为本机传手机无需加价 |
| 80 Gbps | USB 80Gbps 或 Thunderbolt 5 | 10,000 | 1,250 | 仅为本机传手机无需加价 |

**换线后该期待什么。** 5 Gbps 已足以覆盖不少应用层工作负载。买 10 Gbps 的理由是避免线材限制这部手机，兼顾外置 SSD。即便换成 10 Gbps，同一个 App 通过 AFC 也未必比 5 Gbps 明显更快。不要用 60W、100W 或 240W 充电功率判断数据能力。优先考虑长度合适、明确写明 10 Gbps 数据传输的合规线。更换后直连，刷新设备查看 SuperSpeed 或 SuperSpeed+，再用相同大小文件复测。更高档只有兼顾电脑连接雷电扩展坞、显示器或高速硬盘等用途才值得额外考虑。

## 有线与无线方式对比

本机数据与社区案例分开使用。其他设备、方向和接口的结果不能替代同条件复测。稳定性栏列出已验证结果或实际使用约束，不提供没有依据的星级排名。

| 路径 | 速率证据 | 稳定性与操作成本 |
|---|---|---|
| USB + 已配对 App 文稿，当前随附线 | 本轮 23.14–29.20 MB/s | 4/4 校验通过。短测稳定，大文件出现低速段。可校验后续传 |
| Wi‑Fi + 已配对 App 文稿 | 本轮 55.66–65.81 MB/s | 4/4 校验通过。免扫码和搬运。需要设备可发现且在同一局域网 |
| USB 3 + Apple Devices、iTunes 或 AFC | [MacRumors 实测](https://forums.macrumors.com/threads/file-transfer-speed-results-for-iphone-15-pro-series-much-lower-than-advertised.2403915/)中，15 Pro Max 配 10 Gbps 线和 Windows iTunes，4 GB 单文件约 90–110 MB/s，同机 2 万首歌为 35–50 MB/s | 可直达支持共享的 App。速度受客户端、文件数和存储影响。单例不能确定本机速率或 AFC 上限 |
| USB-C 移动 SSD 中转 | [充电头网外接实测](https://www.chongdiantou.com/archives/274263.html)中，15 Pro Max 从盘导入手机，两次约为 125、153 MB/s。另一次从手机导出到盘约 722 MB/s | 导出方向和本次需求相反，不能用它估计导入速度。还需考虑电脑写盘时间、供电和文件系统。测试未隔离线材之外的变量 |
| SMB + iOS 文件 | 本机未测。[一位 Mac 与 iPad 用户](https://www.reddit.com/r/ios/comments/l7p6up)报告 SMB、SFTP 和 WebDAV 都只有约 10 MB/s，无法从这组数据判断具体协议的性能 | 需共享权限和局域网连接。应先确认中断恢复、锁屏和大文件行为 |
| HTTP 或 WebDAV + [dufs](https://github.com/sigoden/dufs) 或 [copyparty](https://github.com/9001/copyparty) | 本机未测。若经过 1 Gbps 有线网卡，原始上限为 125 MB/s | dufs 支持 HTTP 范围请求，续传取决于客户端。需要限制共享范围，通常要自行整理 App 目录 |
| [LocalSend](https://github.com/localsend/localsend/issues/384) | 早期用户反馈有大文件约 20 MB/s 的例子，不能代入当前版本 | 两端需安装。旧版有[特定大文件故障](https://github.com/localsend/localsend/issues/1506)，不据此断言现版本有相同问题。不建议为测速关闭加密 |
| [iMazing](https://imazing.com/iphone-and-android-file-transfer)、爱思助手、3uTools | 缺少同条件数据 | 支持范围、授信与收费因工具而异。本次没有安装或测试这些工具 |

## aoc 及后续接入 NX2Apple

`aoc` 是 Add-On Content，游戏的附加内容，常见例子是 DLC。按 [NX2Apple 的说明](https://github.com/LNPANDY/NX2Apple/blob/main/frontend/README.md)，共享壳每个游戏使用自己的标题 ID 目录。

```text
Documents/
└── games/
    └── <Title ID>/
        ├── romfs.img
        ├── aoc/
        │   └── <附加内容 ID>.img
        └── cheats/
```

主镜像和 aoc 文件夹同级。没有 DLC 的游戏可以没有 aoc。需要 DLC 时保留子目录、文件名与对应版本。一个 IMG 文件不一定等于一套可购买的 DLC。aoc 不用于存放存档，也不是所有游戏都要额外复制的文件夹。

建议 fork 后续保留一个发送队列和两种连接。USB 强制选择本机 USB 设备，Wi‑Fi 经 Bonjour 发现已配对的设备后走 TCP。两条路都走 [pymobiledevice3 的 House Arrest 文稿接口](https://github.com/doronz88/pymobiledevice3/blob/master/pymobiledevice3/services/house_arrest.py)，只接收 [允许文件共享的 App](https://support.apple.com/zh-cn/120402)。按标题 ID 生成目标路径，先发附加内容，再提交主镜像。每份文件先写临时名，核对后改名。同名且内容不同停止，保留原文件。失败后校验已有前缀再续传。队列按文件提交，不保证整批原子性。这里记录集成方案，尚未改动 fork 的启动器。

## 采样边界

- 每轮使用一份新的随机文件，两条路径复用该份文件。前三对为 1 GiB，第四对约 4.30 GB。顺序依次为有线先、无线先、有线先、无线先。传输之间清除仅属于本次测试的临时数据。
- pymobiledevice3 11.78.1，分块 1 MiB，最多 4 个未完成写请求。用单调时钟记录按序处理成功写入确认的瞬间。14354 次写入确认聚合成 429 个区间。曲线代表应用收到确认的速度，不能解读为物理总线速率。
- 比对字节数与电脑及手机端的 SHA-1，并通过 USB 额外回读开头、中间和末尾，大文件还检查跨 4 GiB 边界的内容。校验用于检测意外损坏。采样文件均已清除，未传输正式游戏。
- 手机测试期间保留 USB 插线，Wi‑Fi 组使用独立 TCP 会话。没有覆盖物理拔线、长时间锁屏、多人网络、所有版本及换线后的表现。每轮样本量有限，不据此推导概率或极限。
