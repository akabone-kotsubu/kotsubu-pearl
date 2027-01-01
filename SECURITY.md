# Security

kotsubu-pearl is an unofficial hobby project made by one person. It is not affiliated with the Pearl project,
NVIDIA or any mining pool.

## Reporting a security problem

Please do not open a public issue for a security problem. Report it in private instead:

https://github.com/akabone-kotsubu/kotsubu-pearl/security/advisories/new

This is the "Report a vulnerability" button on the Security tab of this project. You need a GitHub account.
The report is not public: only you and the maintainer can read it.

Please say:

* which version you used (`.\kotsubu-pearl.exe --version`; on Linux: `./kotsubu-pearl --version`), and the SHA-256 of the file,
* what the problem is, and what someone could do with it,
* the steps that make it happen.

Replies can take a while. This project pays no rewards.
Please give the maintainer time to fix the problem before you write about it in public.

Never send a seed phrase, a private key, a wallet file or a password, not even in a private report.
Nobody from this project will ever ask for one.

## Which versions are looked at

Only the newest build on the Releases page of this project:
https://github.com/akabone-kotsubu/kotsubu-pearl/releases

## What belongs here

* The miner connects to a host you did not name.
* A pool, or someone on the network between you and the pool, can make the miner run code, or write files in
  places the README does not list.
* The check of a TLS connection accepts a certificate that it should refuse.
* The status page of `--api-port` can be reached from another computer, or can be used to change something.
* A file on the Releases page does not match the SHA-256 published with it.

## What does not belong here

* A warning from antivirus software about the miner. Mining programs are often flagged; see "Before you start"
  in the README.
* The developer fee. The README describes it, and `.\kotsubu-pearl.exe --fee-info` (on Linux: `./kotsubu-pearl --fee-info`) prints it.
* An ordinary bug, or a question on how to use the miner. Please use the Issues page; see `SUPPORT.md`.
* A problem with a pool, a wallet or the Pearl network itself. Please tell the pool or the Pearl project.
