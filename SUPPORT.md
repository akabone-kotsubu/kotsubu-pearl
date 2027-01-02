# Reporting a problem with kotsubu-pearl

kotsubu-pearl is an unofficial hobby project made by one person. It is not affiliated with the Pearl project,
NVIDIA or any mining pool. Replies can take a while, and not every problem can be fixed.

Reports and questions go to the Issues page of this project:
https://github.com/akabone-kotsubu/kotsubu-pearl/issues

## Before you report

The commands in this guide are written for Windows. On Linux, write `./kotsubu-pearl` where they say `.\kotsubu-pearl.exe`.

1. **Check the file.** On Windows, in PowerShell, `Get-FileHash .\kotsubu-pearl.exe` must print the SHA-256 in `SHA256SUMS.txt` and
   on the release page. On Linux, `sha256sum kotsubu-pearl` must print it. A copy from anywhere else than the Releases page of
   this project cannot be looked into here.
2. **Read "If something goes wrong" in the README.** It lists the messages seen most often and what to do about each.
3. **Run the self-test.** `.\kotsubu-pearl.exe --self-test` needs no pool and no wallet. Say in your report whether it passes.
4. **Look for the same problem** among the open and the closed issues.

## How to report

Open the Issues page, press **New issue** and choose **Bug report**. The form asks for the items below.
For a question on how to use the miner, choose **Question**.

One problem per issue, please.

A security problem does not belong in a public issue. How to report one in private:
https://github.com/akabone-kotsubu/kotsubu-pearl/blob/main/SECURITY.md

## What to include, and where to find it

| Item | Where to find it |
|---|---|
| Version | `.\kotsubu-pearl.exe --version` |
| The line that starts with `diag:` | The miner prints it after an error. It holds the version, the NVIDIA driver version and the kernel build. |
| Your GPU | `.\kotsubu-pearl.exe --list-devices` (number, name, memory of each GPU) |
| Windows version, or Linux distribution | On Windows: press Win+R and run `winver`, for example "Windows 11, version 24H2". On Linux: the distribution and its version, for example "Ubuntu 24.04" (`cat /etc/os-release` shows it). Say so if it is Linux inside Windows (WSL). |
| The command you ran | The command line, or the lines you changed in your copy of `start-example.bat` (on Linux: `start-example.sh`). **Remove your wallet address.** |
| Pool | Host name and port, and whether it is the pool's TLS (SSL) port. Say so if you were mining solo. |
| What happened | What you saw, what you expected, and when it started. Does it happen every time? |
| Exit code | If the miner ended: `start-example.bat` (on Linux: `start-example.sh`) prints "kotsubu-pearl ended with exit code ...". In PowerShell, `$LASTEXITCODE` shows it; in a Linux shell, `echo $?`. 1 is an error, 3 is a stop at a limit (GPU temperature, for example), 4 is the watchdog. |
| Event log | `logs\kotsubu-pearl-<time>.jsonl` (on Linux: `logs/kotsubu-pearl-<time>.jsonl`) in the folder you started the miner from. Paste the lines around the problem, or attach the file as a `.zip`. |
| The last lines in the window | Copy them as text if you can. A screenshot is fine too. |
| Anything unusual about the PC | Antivirus software that removed a file, overclocking or undervolting of the GPU, other programs that were using the GPU, more than one GPU. |

## What not to post

Issues are public. Anyone can read them, and they stay readable.

* **Never post a seed phrase, a private key, a wallet file or a password.** Nobody from this project will ever ask
  for one.
* **Remove your wallet address.** The first lines in the miner's window show it in full, and so does your command
  line. The event log does not: it has `prl1...(62 characters)` in its place.
* **Read a log before you share it.** The event log still has your worker name and the pool's address. With `--background` or
  `--priority`, it also has the names of the programs for which the miner paused (on Linux, with their folders).
* If a path shows your user name on the PC and you do not want it public, replace it.

## What this project can and cannot help with

* It can look into the builds published on the Releases page of this project, on Windows or Linux with an NVIDIA RTX 50 series GPU.
* The Linux build has been checked under WSL2 only. A problem on a PC that boots directly into Linux can be reported, but it may
  not be possible to reproduce it here.
* It cannot help with payouts, balances or accounts at a pool, with wallets, or with the Pearl network itself.
  Please ask the pool or the Pearl project.
* Other GPUs are not supported by this build.
