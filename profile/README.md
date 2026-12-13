# stafeto

**stafeto** is a POSIX operating system on its own capability microkernel, written in Rust for AArch64. Every driver and service runs as an ordinary isolated process, the kernel holds its longest uninterrupted stretch under a measured bound, and ready-made programs such as BusyBox, bash, nginx, Dropbear and Doom run on its POSIX layer. *Stafeto* is Esperanto for "messenger" and "relay".

The home of the project is **https://stafeto.org**.

| | |
|---|---|
| [Documentation](https://stafeto.org/docs/) | Get started, build for stafeto, architecture with diagrams, and reference |
| [Try it](https://stafeto.org/try/) | Run a release in QEMU, or launch the public image on AWS Graviton |
| [Status](https://stafeto.org/status/) | What works, what does not work yet, and what is planned |
| [Releases](https://stafeto.org/releases/) | Notes and files of every release; the latest is 0.8.0 |
| [Packages](https://stafeto.org/packages/) | The signed package index and the packages of every series |
| [Blog](https://stafeto.org/blog/) | Posts about the design and the progress |
| [Security](https://stafeto.org/security/) | How to report a vulnerability: security@stafeto.org |

## Repositories

- [stafeto](https://github.com/stafeto/stafeto): the kernel, the services, the drivers, the tools and the tests. GPL-3.0-or-later, with MIT for the ABI, runtime and protocol crates.
- [relibc](https://github.com/stafeto/relibc): the C library, a fork of Redox's relibc with the stafeto platform.
- [packages](https://github.com/stafeto/packages): the package index of the series published before stafeto.org.

The project is developed by one person, Sergey Subbotin, with AI coding agents working under review: every change goes through a pull request and a full run of the test suite before it is merged.
