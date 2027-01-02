# kotsubu-pearl — an unofficial PearlHash miner for NVIDIA GPUs (Windows and Linux)

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [Türkçe](README.tr.md) | [한국어](README.ko.md) | [Tiếng Việt](README.vi.md)

**Unofficial.** This is a hobby project. It is not affiliated with, or endorsed by, the Pearl project,
NVIDIA or any mining pool.

It is based on *blackwell_pearl_miner* (bpm) by its contributors (ISC license), with changes by kotsubu.
https://github.com/pushsoftnow/blackwell_pearl_miner

Every share is checked with the official Pearl verifier (`zk-pow`) before it is sent to the pool.

For questions and bug reports, please use the Issues page of this project on GitHub: https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## What is in this package

| File | What it is |
|---|---|
| `kotsubu-pearl.exe` | The miner. It is a single file: it needs no other files beside it. |
| `start-example.bat` | An example start file. Copy it, set your pool and wallet in the copy, and double-click the copy. |
| `README.md` | The English original of this description (`README.<language>.md`: the translations). |
| `LICENSE` | License of this program (ISC). |
| `THIRD_PARTY_NOTICES.md` | Components this program builds on (Pearl, CUTLASS, CUDA runtime). |
| `THIRD_PARTY_LICENSES.txt` | License texts of the Rust libraries linked into the program. |
| `SHA256SUMS.txt` | SHA-256 of the files in this package. |

The table shows the Windows package. The Linux package has three other files in place of the first two of the table: see "Linux" below.

## Requirements

* Windows 10 or 11, 64-bit
* NVIDIA GeForce RTX 50 series GPU (compute capability 12.0) with at least 2 GiB of free GPU memory
* A recent NVIDIA graphics driver (one that supports CUDA 12.8 or newer). The CUDA Toolkit is **not** needed.

Tested on a single RTX 50 series card. Other cards of the series are expected to work but have not been tried.
Last tested with NVIDIA driver 621.47.

This build is for the RTX 50 series only. It carries no code for older cards (RTX 40 series and earlier).

For Linux, see "Linux" below.

## Before you start

* **Check the download.** In PowerShell, `Get-FileHash .\kotsubu-pearl.exe` must print the SHA-256 in `SHA256SUMS.txt`
  (in the old command prompt: `certutil -hashfile kotsubu-pearl.exe SHA256`).
  Download only from https://github.com/akabone-kotsubu/kotsubu-pearl/releases.
* **Antivirus.** Mining programs are often flagged by antivirus software, whoever wrote them. Do not turn your
  antivirus off. If it objects, check the hash above and decide for yourself.
* **Windows warning.** `kotsubu-pearl.exe` is not code-signed. When you first start a downloaded copy, Windows may show
  "Windows protected your PC". Check the hash above before you decide to run it.
* **Heat and power.** Mining keeps the GPU under full load. Watch temperature and power draw. When the GPU
  reaches 85 °C, the miner stops mining and exits by itself (`--max-temp`). It changes neither the GPU's power
  limit nor its clock speeds.

## Quick start

1. Open PowerShell in the folder with `kotsubu-pearl.exe`.

2. Run the built-in self-test. It works offline, needs no pool and no wallet, and takes about ten seconds:

   ```powershell
   .\kotsubu-pearl.exe --self-test
   ```

   It must end with `self-test passed`. If it does not, do not mine with this build on this PC.

3. Start mining. Take the pool address from your pool's own page:

   ```powershell
   .\kotsubu-pearl.exe --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
   ```

   `YOUR_ADDRESS` is what your pool asks for (a Pearl address or a pool account ID). `rig1` is any name for this PC.

   Some pools do not read `--worker`: they read the name written after the address, as in `YOUR_ADDRESS/rig1`. If your
   pool's page shows a name that you did not give, write `--wallet YOUR_ADDRESS/rig1` (`--worker` can stay as it is).
   The pool's own page says which form it expects.

   Instead of typing the command each time, you can copy `start-example.bat`, set the same values in the
   copy with a text editor, and double-click the copy.

4. Stop with Ctrl+C. The miner finishes the running step and waits for the pool's last answers.
   A second Ctrl+C exits at once.

## Options

| Option | Meaning |
|---|---|
| `--pool URL` | Pool endpoint: `HOST:PORT`, `stratum+tcp://HOST:PORT`, or `stratum+ssl://HOST:PORT` (TLS). Give the option again for each backup pool |
| `--wallet`, `--worker` | What the pool asks for at login |
| `--password TEXT` | Pool password, if your pool asks for one. Without this option the miner uses the environment variable `POOL_PASSWORD` if it is set, and `x` if it is not |
| `--seconds N` | Stop after N seconds of mining, or when the pool has sent no job in the first N seconds (default: no limit) |
| `--device N` | GPU number (default 0) |
| `--list-devices` | List the GPUs with their numbers for `--device`, then exit |
| `--max-temp C` | Stop mining and exit at this GPU temperature (default 85 °C) |
| `--resume-temp C` | With this option, the miner does not exit at `--max-temp`: it waits, and mines again once the GPU has cooled down to the temperature given here. A wait lasts at least a minute, and it gets longer each time the limit is reached again soon after mining has started again. |
| `--max-rejects N` | Log in to the pool again after N shares rejected in a row (default 10; 0 = never) |
| `--watchdog-seconds N` | End with exit code 4 when mining makes no progress for N seconds, for example because the GPU has stopped answering (default 300; 0 = off) |
| `--api-port PORT` | Status as JSON at `http://127.0.0.1:PORT/` (off by default; this PC only, read-only) |
| `--background` | Pause while another program computes on the GPU. On Windows, while the miner runs with this option, it also gives its own GPU work the lowest priority, so that the work of other programs goes first. This changes no Windows setting, and the low priority ends when the miner ends. |
| `--tune` | Time the kernel variants that come with the program once on your GPU, and use the fastest from then on |
| `--log PATH` | Event log as JSON lines (default `logs\kotsubu-pearl-<time>.jsonl`) |
| `--cpu` | Mine on the processor instead of the GPU (experimental, far slower than a GPU; needs AVX2) |
| `--json` | Print the events as JSON lines instead of the normal display (for monitoring tools) |

`.\kotsubu-pearl.exe --help` lists more options.

The exit code of `kotsubu-pearl.exe` tells a script how a mining run ended:

| Exit code | Meaning |
|---|---|
| 0 | You pressed Ctrl+C once, or the time of `--seconds` was over and the pool had accepted at least one share |
| 1 | An error. The program also ends with this code after some mistakes in the options on the command line |
| 2 | The other mistakes in the options on the command line, for example an option that does not exist; or the time of `--seconds` was over and the pool had accepted no share |
| 3 | The GPU reached the limit of `--max-temp`, or the GPU's power limit was not the one given with `--power-limit` |
| 4 | Mining made no progress for the time of `--watchdog-seconds` |
| 130 | You pressed Ctrl+C a second time |

With `stratum+ssl://` the pool's certificate is checked against the public certificate authorities and against
the host name. There is no option to skip that check: a pool with a self-signed certificate is refused.

By default the miner opens no port for incoming connections. With `--api-port PORT` it gives its status as JSON
at `http://127.0.0.1:PORT/` (speed, shares, pool, GPU temperature). Only programs on this PC can reach it, it is
read-only (nothing can be stopped or changed through it), and the wallet address is not shown (it is
replaced by the same mask as in the event log). A monitoring tool
can also read the `--json` output or the event log.

## More than one GPU

One `kotsubu-pearl.exe` process mines on one GPU. On a PC with several GPUs, start one process per GPU: `--device 0`,
`--device 1` and so on. With `start-example.bat`, make one copy of the file per GPU and write the option into the `EXTRA` line of each copy.
Give each process its own `--worker` name, so that the pool shows them separately. Give each its own `--log` file as well.
On a pool that reads the name written after the address (see "Quick start"), write a different name after the address
for each process.

This has not been tried on a PC with more than one GPU.

## Linux

The Linux package, `kotsubu-pearl-0.1.4-linux64.tar.gz`, holds the same miner. The rest of this description
applies to it as well. This section lists what is different.

**Checked under WSL2 only.** The Linux build has been built and tested under WSL2 (Ubuntu 24.04 inside Windows,
with the Windows NVIDIA driver). It has not been run on a PC that boots directly into Linux, and not on a mining OS.
Please treat it as experimental.

### What is in the Linux package

| File | What it is |
|---|---|
| `kotsubu-pearl` | The miner. It is a single file: it needs no other files beside it. |
| `start-example.sh` | An example start file. Copy it, set your pool and wallet in the copy, and run the copy. |
| `kotsubu-pearl.service.example` | An example systemd user unit, for running the miner as a service. |

The other files are the same as in the Windows package.

### Requirements on Linux

* 64-bit Linux on an x86-64 processor, with glibc 2.34 or newer (for example Ubuntu 22.04 or later)
* A GPU as listed under "Requirements" above, with the NVIDIA driver for Linux (one that supports CUDA 12.8 or newer).
  The CUDA Toolkit is **not** needed.
* Root is not needed. The miner does not ask for it.

### Check the download and unpack it

```bash
sha256sum kotsubu-pearl-0.1.4-linux64.tar.gz
tar -xzf kotsubu-pearl-0.1.4-linux64.tar.gz
cd kotsubu-pearl-0.1.4-linux64
sha256sum -c SHA256SUMS.txt
```

The first command must print the SHA-256 shown on the release page. The last one must print `OK` for every file.
Download only from https://github.com/akabone-kotsubu/kotsubu-pearl/releases.

### Start

```bash
./kotsubu-pearl --self-test
./kotsubu-pearl --pool HOST:PORT --wallet YOUR_ADDRESS --worker rig1
```

The self-test must end with `self-test passed`. If it does not, do not mine with this build on this PC.
Stop the miner with Ctrl+C, as on Windows.

Instead of typing the command each time, you can copy `start-example.sh` (for example to `start.sh`), set the same
values in the copy with a text editor, and run it with `sh start.sh`. To run the miner as a service, see the
first lines of `kotsubu-pearl.service.example`.

### What else is different

* Where this description says `kotsubu-pearl.exe`, the Linux file is `kotsubu-pearl`. Start it as `./kotsubu-pearl`.
* The GPU kernel library is loaded from memory: the miner writes no library file to a temporary folder.
* The result of `--tune` goes to `~/.cache/kotsubu-pearl/tune.json`. If `XDG_CACHE_HOME` is set, it goes to
  `$XDG_CACHE_HOME/kotsubu-pearl/tune.json` instead.
* The event log is `logs/kotsubu-pearl-<time>.jsonl` in the current folder.
* The notes on antivirus software and on the Windows warning do not apply.
* `--background` is not available under WSL (Linux inside Windows). There the NVIDIA driver does not tell the
  miner's own work from another program's, so with this option the miner would pause again and again because of
  its own work. It refuses to start with `--background` under WSL. If you want `--background` on a Windows PC, use the Windows package.
* On a PC that boots directly into Linux, this build has not been run with `--background`.
* The Linux build has one more option, `--priority PATH`: the miner pauses while the named program computes on
  the GPU. Under WSL it does not work: the NVIDIA driver there does not say which program computes on the GPU,
  so the miner does not pause for the named program, or pauses for a moment and resumes while that program
  still computes. When it is started with `--priority` under WSL, the miner prints a note that `--priority` does
  not work there. On a PC that boots directly into Linux, this build has not been run with `--priority`.
* In a problem report, give your Linux distribution and its version in place of the Windows version.

## What the share lines mean

| On screen | Meaning |
|---|---|
| `SHARE ACCEPTED` | The pool accepted the share. |
| `SHARE STALE` | The pool had already moved on to the next job when the share arrived. Nothing is wrong: this happens now and then on every pool. |
| `SHARE REJECTED` | The pool refused the share for another reason. This should not happen. If it keeps happening, stop and report it. After 10 in a row the miner logs in to the pool again by itself (`--max-rejects`). |

If the connection to the pool is lost, the miner tries again every few seconds until it is back.

## If something goes wrong

| What you see | What to do |
|---|---|
| The window closes at once when you double-click `kotsubu-pearl.exe` | The miner needs options. Start it from PowerShell, or from a copy of `start-example.bat`. |
| Windows shows "Windows protected your PC" | The file is not code-signed and is new to Windows. Check the SHA-256 first, then decide for yourself. |
| `kotsubu-pearl.exe` or `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` is gone | Your antivirus has removed it. See "Before you start". |
| `this build has no kernels for ...` | The GPU is not an RTX 50 series card. This build cannot use it. |
| `invalid device ordinal` | There is no GPU with the number given to `--device`. The first GPU is 0. |
| Another `CUDA ... failed` | Update the NVIDIA driver, restart the PC and run `--self-test` again. |
| `TLS handshake ... invalid peer certificate` | The pool's certificate did not pass the check. Check the host name, and that the port is the pool's TLS (SSL) port. |
| `pool did not authorize` | The pool did not accept the login. Compare `--wallet` and `--worker` with the pool's own page. |
| `mining stopped: GPU temperature ...` | The GPU reached the limit of `--max-temp`. Improve the cooling before you start again. kotsubu-pearl ends with exit code 3 in this case, so a script of your own that restarts it can tell this stop from an error and leave it stopped. With `--resume-temp C` the miner does not end here: it waits, and mines again once the GPU has cooled down to that temperature. Leave the option out if you want the miner to stay stopped after a cooling problem. |
| `WATCHDOG: mining made no progress ...` | The GPU stopped answering, and the miner ended with exit code 4. `start-example.bat` starts it again by itself (up to 5 times). If it keeps happening, update the NVIDIA driver, set any overclocking or undervolting of the GPU back to the default, and check the PC's power supply unit and the cooling. |
| Most shares are `SHARE STALE` | Check your internet connection, or choose a pool server nearer to you. |
| The window shows no new lines | The window is holding its output back; this happens when you click into it and text is selected. Press Esc or Enter. Mining went on meanwhile, and the event log has every line. |

When you report a problem, please include: the line that starts with `diag:` (the miner prints it after an error),
the name of your GPU, your Windows version, the command you ran (with your wallet address removed), and the event log from `logs\`.
The guide for reporting problems says where to find each of these, and what you must not post:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SUPPORT.md

## Developer fee

This build mines for the developer 1 % of the time: after about every hour of mining for you, it mines for the developer for 36 seconds. In pool mining the miner opens a
second login at the same pool (worker name `devfee`) for a short slice at regular intervals and then returns to
your own login; your connection stays open meanwhile. Each slice is shown on screen and in the event log
(`fee_slice`).
The first slice comes about 30 minutes after the start.
The count starts again from zero each time the program starts. A run that ends before the first slice has no slice. A run that ends soon after the first slice has mined for the developer for up to about 2 % of the run's time.
Time during which the miner does not mine is not counted, for example the time the PC sleeps, or the time of a pause by `--resume-temp` or `--background`. When one of these two options pauses the miner while it is mining for the developer, the mining for the developer ends at that moment, and the rest of the 36 seconds is not made up later.
The rate is fixed in this build; there is no option to change it or to switch it off. `.\kotsubu-pearl.exe --fee-info` prints the fee of this build.
The developer's address is not shown on screen. In the event log it is masked in the same way as your own address.

## What the miner writes on your PC

* `%TEMP%\kotsubu-pearl\pearlkernels-*.dll` — the GPU kernel library. It is written from `kotsubu-pearl.exe` at the first start, and
  again whenever the file is missing or differs from the copy inside the program.
  A new version of the program with a changed library writes a new file under another name, and the old file stays. You can delete old files while the miner is not running.
* `%LOCALAPPDATA%\kotsubu-pearl\tune.json` — the result of `--tune`.
* `logs\kotsubu-pearl-<time>.jsonl` in the current folder — the event log. Your wallet address is not written to it: in its
  place the log has only the prefix that every Pearl address begins with, and the length of the address, as in `prl1...(63 characters)`. A login name shorter than 8 characters (a short pool account name, for example) is written as it is. The log still has your worker name and the pool's
  address, so read a log before you share it. With `--background` or `--priority`, the log also has the names of the programs for which the miner paused (on Linux, with their folders).
* `accepted-pool-proof.json` in the folder of the event log — the last share the pool accepted. While the miner writes this file, a temporary file is beside it for a moment (`accepted-pool-proof.json.<number>.tmp`).

It connects only to the pool or pools you name. It has no update check and sends no usage data.

## Status

What has been checked, and what has not:

* Checked: the self-test, and pool mining on three pools, on one RTX 50 series card: on the first pool over
  plain TCP and over TLS (longest run: 2 hours), on the second and on the third over plain TCP for 15 minutes each.
* Checked against a test pool built into the miner only, not on a real pool: reconnecting after a lost connection.
* `--background` has been checked on one Windows 11 PC only. Against a test pool built into the miner, another
  program started to compute on the GPU 13 times, and the miner paused each time. On the first pool, this happened
  6 times: the miner paused each time, and after each pause shares were accepted again.
* The Windows build itself has run on the first pool for 35 minutes over TLS, with `--background`. In the 35 minutes, this build made one
  switch to the fee login and back. On the user's login, every share but one was accepted; that one arrived after the pool had already moved on to the next job (`SHARE STALE`). During the 36 seconds on the fee login, no share was found. The other runs were made with several earlier builds.
* The Linux build: checked under WSL2 only (the self-test, a test pool built into the miner, and a run on the first
  pool for 35 minutes over TLS). In the 35 minutes, this build made one switch to the fee login and back. On the
  user's login, every share was accepted. On the fee login, one share was found, and it was accepted. This build has not been run on a PC that boots directly into Linux.
* Not checked yet: runs longer than 2 hours, other pools, other GPUs, more than one GPU,
  a PC on which neither the CUDA Toolkit nor Visual Studio has ever been installed.

Please treat this as an early build.

## License

ISC, see `LICENSE`. Third-party components keep their own licenses: see `THIRD_PARTY_NOTICES.md` and
`THIRD_PARTY_LICENSES.txt`.

This software is provided as is, without warranty. Use it at your own risk.
