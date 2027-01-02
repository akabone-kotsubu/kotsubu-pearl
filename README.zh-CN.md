# kotsubu-pearl — 面向 NVIDIA 显卡的非官方 PearlHash 挖矿程序（Windows 和 Linux）

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

> 本文是 README.md（英文）的译文。如有出入，以英文版为准。

**非官方。** 这是一个业余爱好项目，与 Pearl 项目、NVIDIA 以及任何矿池均无关联，也未获得它们的认可。

本程序基于 *blackwell_pearl_miner*（bpm，ISC 许可证，作者为该项目的各位贡献者），由 kotsubu 修改。
https://github.com/pushsoftnow/blackwell_pearl_miner

每一个份额（share）在提交给矿池之前，都会先用 Pearl 官方验证程序（`zk-pow`）检查。

提问和报告问题，请使用本项目在 GitHub 上的 Issues 页面：https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## 压缩包内容

| 文件 | 说明 |
|---|---|
| `kotsubu-pearl.exe` | 挖矿程序本体。它是单个文件：旁边不需要任何其他文件。 |
| `start-example.bat` | 启动文件示例。复制一份，在副本中填入你的矿池和钱包，然后双击副本。 |
| `README.md` | 本说明的英文原文（`README.<language>.md` 为各语言译文）。 |
| `LICENSE` | 本程序的许可证（ISC）。 |
| `THIRD_PARTY_NOTICES.md` | 本程序所使用的组件（Pearl、CUTLASS、CUDA 运行库）。 |
| `THIRD_PARTY_LICENSES.txt` | 程序中链接的 Rust 库的许可证全文。 |
| `SHA256SUMS.txt` | 压缩包内各文件的 SHA-256。 |

表中列出的是 Windows 版压缩包。Linux 版压缩包中，表中的前两个文件换成了另外三个文件，请参阅下文的“Linux”。

## 运行要求

* Windows 10 或 11，64 位
* NVIDIA GeForce RTX 50 系列显卡（compute capability 12.0），至少 2 GiB 可用显存
* 较新的 NVIDIA 显卡驱动（支持 CUDA 12.8 或更高版本）。**不需要**安装 CUDA Toolkit。

仅在一块 RTX 50 系列显卡上测试过。同系列的其他显卡预计可以运行，但尚未试过。
最近一次测试使用的是 NVIDIA 驱动 621.47。

本版本仅适用于 RTX 50 系列。其中不包含面向旧款显卡（RTX 40 系列及更早）的代码。

关于 Linux，请参阅下文的“Linux”。

## 开始之前

* **校验下载的文件。** 在 PowerShell 中运行 `Get-FileHash .\kotsubu-pearl.exe`，输出的 SHA-256 必须与 `SHA256SUMS.txt`
  中的一致（在旧式的命令提示符中：`certutil -hashfile kotsubu-pearl.exe SHA256`）。请只从 https://github.com/akabone-kotsubu/kotsubu-pearl/releases 下载。
* **杀毒软件。** 无论作者是谁，挖矿程序都经常被杀毒软件报毒。请不要关闭杀毒软件。如果它报毒，请先核对上面的
  哈希值，再自行决定。
* **Windows 警告。** `kotsubu-pearl.exe` 没有代码签名。首次运行下载的文件时，Windows 可能会显示
  "Windows protected your PC"（中文为“Windows 已保护你的电脑”）。在决定是否运行之前，请先核对上面的哈希值。
* **温度与功耗。** 挖矿时显卡会持续满载。请留意温度和功耗。显卡达到 85 °C 时，程序会自动停止挖矿并退出（`--max-temp`）。
  程序既不会修改显卡的功耗上限，也不会修改它的时钟频率。

## 快速开始

1. 在 `kotsubu-pearl.exe` 所在的文件夹中打开 PowerShell。

2. 运行内置自检。自检不联网，不需要矿池和钱包，大约十秒钟完成：

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   最后必须显示 `self-test passed`。如果没有显示，请不要在这台电脑上用这个版本挖矿。

3. 开始挖矿。矿池地址请以矿池官方页面为准：

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` 填矿池要求的内容（Pearl 地址或矿池账户 ID）。`rig1` 是给这台电脑起的名字，可以随意填写。

   有些矿池不读取 `--worker`，而是读取写在地址后面的名字（形如 `YOUR_ADDRESS/rig1`）。
   如果矿池页面上显示的名字不是您设置的，请写成 `--wallet YOUR_ADDRESS/rig1`（`--worker` 可以保留不动）。
   具体用哪种写法，以矿池自己的页面为准。

   如果不想每次都输入命令，可以复制 `start-example.bat`，用文本编辑器在副本中填好同样的值，然后双击副本。

4. 按 Ctrl+C 停止。程序会完成正在进行的步骤，并等待矿池的最后答复。再按一次 Ctrl+C 则立即退出。

## 选项

| 选项 | 含义 |
|---|---|
| `--pool URL` | 矿池地址：`HOST:PORT`、`stratum+tcp://HOST:PORT` 或 `stratum+ssl://HOST:PORT`（TLS）。为每个备用矿池再写一次本选项 |
| `--wallet`, `--worker` | 登录矿池时使用的信息 |
| `--password TEXT` | 矿池密码（矿池要求时填写）。不加这个选项时，如果设置了环境变量 `POOL_PASSWORD`，程序就使用它的值；没有设置则使用 `x` |
| `--seconds N` | 挖矿 N 秒后停止；或者矿池在最初的 N 秒内没有发来任何任务时停止（默认：不限时） |
| `--device N` | 显卡编号（默认 0） |
| `--list-devices` | 列出显卡及其用于 `--device` 的编号，然后退出 |
| `--max-temp C` | 显卡达到该温度时停止挖矿并退出（默认 85 °C） |
| `--resume-temp C` | 加上本选项后，程序在达到 `--max-temp` 时不会退出，而是先等待，在显卡降到这里指定的温度后再次挖矿。每次等待至少持续一分钟；每当重新开始挖矿后不久再次达到上限，等待时间都会变得更长。 |
| `--max-rejects N` | 连续 N 个份额被拒绝后重新登录矿池（默认 10，0 表示从不） |
| `--watchdog-seconds N` | 挖矿连续 N 秒没有进展时（例如因为显卡已不再响应），以退出码 4 结束（默认 300，0 表示关闭） |
| `--api-port PORT` | 在 `http://127.0.0.1:PORT/` 以 JSON 提供状态（默认关闭；仅限本机，只读） |
| `--background` | 有其他程序使用显卡计算时，本程序暂停。在 Windows 上，使用本选项运行期间，本程序还会把自己的显卡计算任务设为最低优先级，让其他程序的任务先执行。这不会更改 Windows 的任何设置；本程序退出后，这一最低优先级也随之失效。 |
| `--tune` | 在你的显卡上对程序自带的计算内核（kernel）变体测速一次，并从此使用其中最快的一个 |
| `--log PATH` | 事件日志，每行一条 JSON（默认 `logs\kotsubu-pearl-<time>.jsonl`） |
| `--cpu` | 用处理器而不是显卡挖矿（实验性功能，比显卡慢得多；需要 AVX2） |
| `--json` | 不使用普通的显示方式，而是把事件按每行一条 JSON 输出（供监控工具使用） |

`.\kotsubu-pearl.exe --help` 会列出更多选项。

脚本可以根据 `kotsubu-pearl.exe` 的退出码判断一次挖矿运行是怎样结束的：

| 退出码 | 含义 |
|---|---|
| 0 | 你按了一次 Ctrl+C；或者 `--seconds` 的时间已到，并且矿池在此之前至少接受了一个份额 |
| 1 | 出错。命令行选项中的某些错误也会使程序以此代码结束 |
| 2 | 命令行选项中的其余错误，例如不存在的选项；或者 `--seconds` 的时间已到，而矿池在此之前没有接受任何份额 |
| 3 | 显卡达到了 `--max-temp` 的上限；或者显卡的功耗上限与 `--power-limit` 指定的值不同 |
| 4 | 在 `--watchdog-seconds` 规定的时间内，挖矿没有进展 |
| 130 | 你第二次按了 Ctrl+C |

使用 `stratum+ssl://` 时，程序会对照公共证书颁发机构和主机名来校验矿池的证书。
没有跳过这项校验的选项：使用自签名证书的矿池会被拒绝。

默认情况下，程序不会打开任何用于接受外来连接的端口。加上 `--api-port PORT` 后，可通过 `http://127.0.0.1:PORT/` 以 JSON 读取状态（速度、份额、矿池、显卡温度）。只有本机上的程序可以访问，且为只读（通过它无法停止或更改任何东西），钱包地址不会显示（取而代之的是与事件日志中相同的掩码）。监控工具也可以读取 `--json` 的输出或事件日志。

## 多块显卡

一个 `kotsubu-pearl.exe` 进程在一块显卡上挖矿。在有多块显卡的电脑上，请为每块显卡各启动一个进程：`--device 0`、`--device 1`，依此类推。
使用 `start-example.bat` 时，请为每块显卡各复制一份该文件，并把这个选项写进每份副本的 `EXTRA` 一行。
请给每个进程设置各自的矿工名（`--worker`），让矿池把它们分开显示。也请给每个进程设置各自的 `--log` 文件。
对于读取地址后面名字的矿池（见“快速开始”），请在地址后面为每个进程写上不同的名字。

尚未在有多块显卡的电脑上试过。

## Linux

Linux 版压缩包 `kotsubu-pearl-0.1.4-linux64.tar.gz` 中是同一个挖矿程序。本说明的其余内容对它同样适用。
本节列出不同之处。

**仅在 WSL2 下确认过。** Linux 版是在 WSL2 下构建并测试的（Windows 中的 Ubuntu 24.04，使用 Windows 的 NVIDIA 驱动）。
它尚未在开机直接进入 Linux 的电脑上运行过，也尚未在挖矿专用操作系统上运行过。请把它当作实验性版本看待。

### Linux 版压缩包的内容

| 文件 | 说明 |
|---|---|
| `kotsubu-pearl` | 挖矿程序本体。它是单个文件：旁边不需要任何其他文件。 |
| `start-example.sh` | 启动文件示例。复制一份，在副本中填入你的矿池和钱包，然后运行副本。 |
| `kotsubu-pearl.service.example` | systemd 用户单元示例，用于把挖矿程序作为服务运行。 |

其余文件与 Windows 版压缩包中的相同。

### Linux 上的运行要求

* x86-64 处理器上的 64 位 Linux，glibc 为 2.34 或更高版本（例如 Ubuntu 22.04 或更高版本）
* 上文“运行要求”中列出的显卡，以及适用于 Linux 的 NVIDIA 驱动（支持 CUDA 12.8 或更高版本）。
  **不需要**安装 CUDA Toolkit。
* 不需要 root 权限。程序不会请求该权限。

### 校验下载的文件并解压

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

第一条命令输出的 SHA-256 必须与发布页面上显示的一致。最后一条命令必须对每个文件都输出 `OK`。
请只从 https://github.com/akabone-kotsubu/kotsubu-pearl/releases 下载。

### 启动

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

自检最后必须显示 `self-test passed`。如果没有显示，请不要在这台电脑上用这个版本挖矿。
与 Windows 上一样，按 Ctrl+C 停止程序。

如果不想每次都输入命令，可以复制 `start-example.sh`（例如复制为 `start.sh`），用文本编辑器在副本中填好同样的值，
然后用 `sh start.sh` 运行它。要把程序作为服务运行，请看 `kotsubu-pearl.service.example` 开头的几行。

### 其他不同之处

* 本说明中写 `kotsubu-pearl.exe` 的地方，Linux 上的文件是 `kotsubu-pearl`。请用 `./kotsubu-pearl` 启动它。
* 显卡计算内核（kernel）库从内存中加载：程序不会向临时文件夹写入任何库文件。
* `--tune` 的结果写入 `~/.cache/kotsubu-pearl/tune.json`。如果设置了 `XDG_CACHE_HOME`，则改为写入
  `$XDG_CACHE_HOME/kotsubu-pearl/tune.json`。
* 事件日志是当前文件夹下的 `logs/kotsubu-pearl-<time>.jsonl`。
* 关于杀毒软件和 Windows 警告的说明不适用。
* `--background` 在 WSL（Windows 中的 Linux）下不可用。在 WSL 下，NVIDIA 驱动不区分挖矿程序自己的计算和其他程序的计算，
  因此，假如带这个选项运行，挖矿程序就会因为自己的计算而一次又一次地暂停。在 WSL 下加上 `--background` 时，挖矿程序拒绝启动。
  如果想在 Windows 电脑上使用 `--background`，请使用 Windows 版压缩包。
* 在开机直接进入 Linux 的电脑上，尚未带 `--background` 选项运行过本版本。
* Linux 版多了一个选项 `--priority PATH`：指定的程序使用显卡计算时，挖矿程序暂停。在 WSL 下它不起作用：
  那里的 NVIDIA 驱动不会告知是哪个程序在使用显卡计算，因此挖矿程序不会为指定的程序暂停，
  或者暂停片刻后，在该程序仍在计算时就恢复挖矿。在 WSL 下加上 `--priority` 启动时，挖矿程序会输出一条提示，
  说明 `--priority` 在那里不起作用。在开机直接进入 Linux 的电脑上，尚未带 `--priority` 选项运行过本版本。
* 报告问题时，请提供你的 Linux 发行版及其版本，以代替 Windows 版本。

## 份额信息行的含义

| 屏幕显示 | 含义 |
|---|---|
| `SHARE ACCEPTED` | 矿池接受了这个份额。 |
| `SHARE STALE` | 份额送达时，矿池已经转到下一个任务。这不是故障：在任何矿池上都会偶尔发生。 |
| `SHARE REJECTED` | 矿池因其他原因拒绝了这个份额。这种情况不应该发生。如果反复发生，请停止并报告。连续 10 个被拒绝后，程序会自动重新登录矿池（`--max-rejects`）。 |

如果与矿池的连接中断，程序会每隔几秒重试一次，直到连接恢复。

## 遇到问题时

| 现象 | 处理方法 |
|---|---|
| 双击 `kotsubu-pearl.exe` 后窗口立即关闭 | 程序需要带选项运行。请从 PowerShell 启动，或用 `start-example.bat` 的副本启动。 |
| Windows 显示 "Windows protected your PC"（中文为“Windows 已保护你的电脑”） | 该文件没有代码签名，而且对 Windows 来说是新文件。请先核对 SHA-256，再自行决定。 |
| `kotsubu-pearl.exe` 或 `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` 不见了 | 被你的杀毒软件删除了。请参阅“开始之前”。 |
| `this build has no kernels for ...` | 这块显卡不是 RTX 50 系列显卡。本版本无法使用它。 |
| `invalid device ordinal` | 没有 `--device` 所指定编号的显卡。第一块显卡是 0。 |
| 其他的 `CUDA ... failed` | 请更新 NVIDIA 驱动，重启电脑，然后再运行一次 `--self-test`。 |
| `TLS handshake ... invalid peer certificate` | 矿池的证书未通过校验。请检查主机名，并确认端口是矿池的 TLS（SSL）端口。 |
| `pool did not authorize` | 矿池没有接受登录。请把 `--wallet` 和 `--worker` 与矿池官方页面核对。 |
| `mining stopped: GPU temperature ...` | 显卡达到了 `--max-temp` 的上限。再次启动前请先改善散热。这种情况下 kotsubu-pearl 以退出码 3 结束，因此你自己编写的自动重启脚本可以把这次停止与错误区分开，让程序保持停止。加上 `--resume-temp C` 后，程序不会在此结束，而是等待显卡降到该温度后继续挖矿。如果希望程序在散热出问题后保持停止，请不要加这个选项。 |
| `WATCHDOG: mining made no progress ...` | 显卡不再响应，程序已以退出码 4 结束。`start-example.bat` 会自动重新启动它（最多 5 次）。如果反复发生，请更新 NVIDIA 驱动，把显卡的所有超频或降压设置恢复为默认值，并检查电脑的电源和散热。 |
| 大部分份额都是 `SHARE STALE` | 请检查你的网络连接，或选择离你更近的矿池服务器。 |
| 窗口不再出现新的行 | 窗口暂停了输出：在窗口内点击并选中文字时会这样。请按 Esc 或 Enter。在此期间挖矿仍在继续，事件日志中保留了所有的行。 |

报告问题时，请附上：以 `diag:` 开头的那一行（程序在出错后会输出它）、你的显卡名称、你的 Windows 版本、
你运行的命令（去掉你的钱包地址）、以及 `logs\` 中的事件日志。
问题报告指南说明了上述各项在哪里可以找到，以及哪些内容不能发布：
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## 开发者费用

本版本有 1% 的时间为开发者挖矿：每为你挖矿大约一小时后，它就为开发者挖矿 36 秒。在矿池挖矿时，程序会按固定的间隔在同一个矿池以第二个登录身份
（矿工名 `devfee`）挖矿一小段时间，然后切回你自己的登录身份；在此期间，你自己的连接不会断开。每一次切换都会
显示在屏幕上，并记录在事件日志中（`fee_slice`）。
第一次切换大约在启动后 30 分钟。
每次启动程序，计时都从零重新开始。在第一次切换之前就结束的运行，一次切换也没有。在第一次切换之后不久就结束的运行，为开发者挖矿的时间最多约占这次运行时间的 2%。
程序没有在挖矿的时间不计算在内，例如电脑睡眠的时间，或者因 `--resume-temp` 或 `--background` 选项而暂停的时间。如果在为开发者挖矿的过程中，这两个选项之一使程序暂停，为开发者的挖矿就在那一刻结束，36 秒中剩下的部分以后也不会补上。
费率在本版本中是固定的，没有更改或关闭它的选项。运行 `.\kotsubu-pearl.exe --fee-info` 会显示本版本的开发者费用。
开发者的地址不会显示在屏幕上。在事件日志中，它会以与你自己的地址相同的方式被遮盖。

## 程序会在你的电脑上写入什么

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — 显卡计算内核（kernel）库。首次启动时由 `kotsubu-pearl.exe` 写出；此后只要该文件缺失，或者与程序内的那一份不同，就会再次写出。如果新版本程序中的库有变化，程序会用另一个文件名写出新文件，旧文件仍然保留。旧文件可以在程序没有运行时删除。
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — `--tune` 的结果。
* 当前文件夹下的 `logs\kotsubu-pearl-<time>.jsonl` — 事件日志。你的钱包地址不会写入其中：在它的位置上，日志只记录每个 Pearl 地址开头都有的前缀，以及地址的长度，
  例如 `prl1...(63 characters)`。少于 8 个字符的登录名（例如较短的矿池账户名）会原样写入。日志中仍然有你的矿工名和矿池地址，所以把日志发给别人之前，请先看一遍。使用 `--background` 或 `--priority` 时，日志中还会有导致本程序暂停的那些程序的名称（在 Linux 上还包括这些程序所在的文件夹）。
* 与事件日志在同一文件夹中的 `accepted-pool-proof.json` — 矿池最近一次接受的份额。程序写这个文件时，旁边会短暂出现一个临时文件（`accepted-pool-proof.json.<number>.tmp`）。

程序只连接你指定的一个或多个矿池。它不检查更新，也不发送使用数据。

## 测试状态

已经验证和尚未验证的内容：

* 已验证：自检；在三个矿池上挖矿（一块 RTX 50 系列显卡）：在第一个矿池上通过普通 TCP 连接和 TLS 连接都运行过（最长一次运行 2 小时），
  在第二个和第三个矿池上通过普通 TCP 连接各运行了 15 分钟。
* 仅在本程序内置的测试矿池上验证过、未在真实矿池上验证：连接中断后的重新连接。
* `--background` 仅在一台 Windows 11 电脑上验证过。在本程序内置的测试矿池上，另一个程序先后 13 次开始使用显卡计算，本程序每次都暂停了。
  在第一个矿池上，同样的情况出现了 6 次，本程序每次都暂停了，而且每次暂停结束后，份额都重新被接受。
* Windows 版自身已在第一个矿池上通过 TLS 运行过 35 分钟，运行时使用了 `--background`。在这 35 分钟里，该版本完成了一次往返切换：切换到开发者费用的登录身份，再切换回来。
  在用户的登录身份下，除一个份额外，所有份额都被接受了；那个份额送达时，矿池已经转到下一个任务（`SHARE STALE`）。在开发者费用的登录身份下的那 36 秒里，没有找到任何份额。
  其余的运行是用几个更早的版本完成的。
* Linux 版：仅在 WSL2 下验证过（自检、本程序内置的测试矿池，以及一次在第一个矿池上通过 TLS 进行的 35 分钟运行）。
  在这 35 分钟里，该版本完成了一次往返切换：切换到开发者费用的登录身份，再切换回来。在用户的登录身份下，所有份额都被接受了。
  在开发者费用的登录身份下，找到了一个份额，并且已被接受。该版本尚未在开机直接进入 Linux 的电脑上运行过。
* 尚未验证：超过 2 小时的连续运行、其他矿池、其他显卡、多块显卡、
  既从未安装过 CUDA Toolkit 也从未安装过 Visual Studio 的电脑。

请把本版本当作早期版本看待。

## 许可证

ISC，见 `LICENSE`。第三方组件适用各自的许可证，见 `THIRD_PARTY_NOTICES.md` 和 `THIRD_PARTY_LICENSES.txt`。

本软件按“现状”提供，不附带任何担保。使用风险由你自行承担。
