# YNIX releases

YNIX is a UNIX-like microkernel operating system, written in Rust. It runs on 64-bit Arm processors, and on 64-bit
processors of Intel and AMD. It has many users, SSH, a desktop on PCs, and clusters in which running programs
can move from one machine to another.

This repository has no code. It has the finished, signed files: **images** to start or install YNIX, and **packages**
with programs for it.

> **YNIX is not at version 1.0 yet.** Tests, security and speed still need work. Try it on a machine and a disk
> that you do not need for anything else.

![The desktop of YNIX, with a terminal, the file manager and the settings](images/desktop.png)

## Downloads

The newest version is **0.9.4**.

| For | File | Size |
| --- | --- | --- |
| A PC with an Intel or AMD processor | [`ynix-0.9.4-stick.img.gz`](https://github.com/yvmori1/ynix-release/releases/download/x86_64/images/ynix-0.9.4-stick.img.gz), for a USB stick | 44 MB |
| QEMU on Arm, such as a Mac with Apple silicon | [`ynix-0.9.4.efi.gz`](https://github.com/yvmori1/ynix-release/releases/download/aarch64/images/ynix-0.9.4.efi.gz) and [`ynix-0.9.4-files.qcow2`](https://github.com/yvmori1/ynix-release/releases/download/aarch64/images/ynix-0.9.4-files.qcow2) | 37 MB and 0.5 MB |
| QEMU on Intel or AMD | [`ynix-0.9.4.efi.gz`](https://github.com/yvmori1/ynix-release/releases/download/x86_64/images/ynix-0.9.4.efi.gz) and [`ynix-0.9.4-files.qcow2`](https://github.com/yvmori1/ynix-release/releases/download/x86_64/images/ynix-0.9.4-files.qcow2) | 42 MB and 0.5 MB |
| Google Cloud, Arm | [`ynix-0.9.4.tar.gz`](https://github.com/yvmori1/ynix-release/releases/download/aarch64/images/ynix-0.9.4.tar.gz) | 46 MB |
| Google Cloud, Intel and AMD | [`ynix-0.9.4.tar.gz`](https://github.com/yvmori1/ynix-release/releases/download/x86_64/images/ynix-0.9.4.tar.gz) | 52 MB |

Everything else is in the releases:

| | Arm (`aarch64`) | Intel and AMD (`x86_64`) |
| --- | --- | --- |
| Images | [aarch64/images](https://github.com/yvmori1/ynix-release/releases/tag/aarch64%2Fimages) | [x86_64/images](https://github.com/yvmori1/ynix-release/releases/tag/x86_64%2Fimages) |
| Packages | [aarch64/packages](https://github.com/yvmori1/ynix-release/releases/tag/aarch64%2Fpackages) | [x86_64/packages](https://github.com/yvmori1/ynix-release/releases/tag/x86_64%2Fpackages) |
| Sources | [aarch64/sources](https://github.com/yvmori1/ynix-release/releases/tag/aarch64%2Fsources) | [x86_64/sources](https://github.com/yvmori1/ynix-release/releases/tag/x86_64%2Fsources) |

## Try it on a PC

YNIX starts from a USB stick of 1 GB or more. It then runs in memory, and leaves the disks of the PC alone.

1. Unpack the image: `gunzip ynix-0.9.4-stick.img.gz`
2. Write it to the stick. **This erases the whole stick, or another disk if you name the wrong one**, so look at the name and
   the size first. On a Mac, the first command shows the number of the stick. Put this number into both names, `/dev/disk4` and
   `/dev/rdisk4`, in place of the 4:

   ```sh
   diskutil list external
   diskutil unmountDisk /dev/disk4
   sudo dd if=ynix-0.9.4-stick.img of=/dev/rdisk4 bs=4m
   diskutil eject /dev/disk4
   ```

3. In the settings of the PC's firmware, turn off Secure Boot and CSM.
4. Start from the stick, and log in as `root`. At first, `root` has no password. Set one with `passwd`.

To install YNIX on a disk, enter `install-ynix`. It asks which disk to use, and starts only after the word `erase`.
**Everything on that disk is lost.** The other disks stay as they are.

So far, YNIX was tried on one real PC. Network cards of Intel (I219) and USB network adapters that speak NCM work. Most
other network cards, Wi-Fi and sound do not work yet. The desktop draws without the help of the graphics card.

## Try it in QEMU

YNIX also starts on a computer of your own in QEMU, a program that runs a whole machine. Get the two files for the
processor of your computer, `.efi.gz` and `-files.qcow2`, and put them in one folder. Then log in as `root`, and leave with
`poweroff`. Your files stay in `ynix-0.9.4-files.qcow2`.

**Arm**, for example a Mac with Apple silicon, after `brew install qemu`:

```sh
gunzip ynix-0.9.4.efi.gz
qemu-system-aarch64 -machine virt,gic-version=3 -cpu max,pauth-impdef=on -smp 4 -m 1G -nographic \
    -bios edk2-aarch64-code.fd -device virtio-rng-pci -kernel ynix-0.9.4.efi \
    -drive file=ynix-0.9.4-files.qcow2,format=qcow2,if=none,id=files -device nvme,drive=files,serial=files \
    -netdev user,id=net,hostfwd=tcp:127.0.0.1:2222-:22 -device virtio-net-pci,netdev=net
```

On Ubuntu, the firmware behind `-bios` is `/usr/share/qemu-efi-aarch64/QEMU_EFI.fd`, from the package `qemu-efi-aarch64`.

**Intel and AMD**, on Ubuntu with the packages `qemu-system-x86` and `ovmf`:

```sh
gunzip ynix-0.9.4.efi.gz
qemu-system-x86_64 -machine q35 -cpu max -smp 4 -m 2G -nographic \
    -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
    -device virtio-rng-pci -kernel ynix-0.9.4.efi \
    -drive file=ynix-0.9.4-files.qcow2,format=qcow2,if=none,id=files -device nvme,drive=files,serial=files \
    -netdev user,id=net,hostfwd=tcp:127.0.0.1:2222-:22 -device virtio-net-pci,netdev=net
```

## Packages

On YNIX, `pkg` installs programs, checks their signatures and updates them. You do not have to download the files by hand:

```sh
pkg search
pkg install vim git
pkg update
```

| Package | What it is | Arm | Intel and AMD |
| --- | --- | --- | --- |
| `awk` | The original awk of Aho, Weinberger and Kernighan | 20231127-4 | 20231127-4 |
| `bash` | GNU Bash, the shell that users get after a login | 5.3.20-4 | 5.3.20-4 |
| `browser` | The web browser for the desktop, with WebKit | – | 2.54.6-2 |
| `bzip2` | Make files smaller, and unpack files that end with .bz2 | 1.0.8-1 | 1.0.8-1 |
| `ca-certificates` | Whom to believe about the names of HTTPS servers, the list of Mozilla | 1.0.12 | 1.0.12 |
| `clang` | The compiler for C and C++, with the linker, the headers and the libraries | 23.1.8-6 | 23.1.8-6 |
| `cmake` | Finds out how to build a project, and writes the files for make or Ninja | 4.5.2-5 | 4.5.2-5 |
| `curl` | Get and send data with HTTPS, HTTP, FTP and other protocols | 8.24.0-4 | 8.24.0-4 |
| `diffutils` | GNU diff, cmp, diff3 and sdiff, which compare files | 3.10-4 | 3.10-4 |
| `equilibrix` | Equilibrix, the storage of a cluster: volumes with copies on several machines | 0.2.6 | 0.2.6 |
| `findutils` | find and xargs of uutils | 0.11.0-4 | 0.11.0-4 |
| `gawk` | GNU awk, a language for work with text, with more than awk has | 5.4.2-1 | 5.4.2-1 |
| `git` | Git, the history of files and work on them together | 2.98.0-4 | 2.98.0-4 |
| `go` | The compiler and the tools for the programming language Go | 1.27.5-1 | 1.27.5-1 |
| `google-guest-agent` | Users, OS Login, SSH keys, scripts and clock from the metadata of Google Cloud | 0.2.1 | 0.2.1 |
| `grep` | GNU grep, which searches for text | 3.11-4 | 3.11-4 |
| `gzip` | GNU gzip, which makes files smaller | 1.15-4 | 1.15-4 |
| `jaq` | Search and change JSON, YAML, TOML, XML, CBOR and CSV, with the language of jq | 3.3.0-1 | 3.3.0-1 |
| `less` | less, which shows text page by page | 710-5 | 710-5 |
| `llama` | Runs language models on the processor or the graphics card | – | b13849-1 |
| `make` | GNU make, which builds what has changed in a project | 4.4.1-5 | 4.4.1-5 |
| `ninja` | Builds what has changed in a project, as fast as possible | 1.13.2-5 | 1.13.2-5 |
| `openssh-client` | OpenSSH: log in on other machines, copy files, and make keys | 10.6p2-4 | 10.6p2-4 |
| `openssh-server` | OpenSSH: let users log in over the network | 10.6p2-6 | 10.6p2-6 |
| `qemu` | Run other systems for Intel and Arm in a machine that is only a program | 11.2.0-2 | 11.2.0-2 |
| `ripgrep` | Search for text in all files of a directory | 16.0.0-4 | 16.0.0-4 |
| `rust-system` | Compile YNIX with the package rust, for Arm, Intel and AMD | 1.97.0-6 | 1.97.0-6 |
| `rust-tools` | Clippy, rustfmt and rust-analyzer, to check and write programs in Rust | 1.97.0-6 | 1.97.0-6 |
| `rust` | The Rust compiler and Cargo | 1.97.0-7 | 1.97.0-7 |
| `sed` | GNU sed, which changes text | 4.9-4 | 4.9-4 |
| `tar` | GNU tar, which puts many files into one archive | 1.35-4 | 1.35-4 |
| `vim` | Vim, an editor for text and programs, also as vi | 9.2.1600-4 | 9.2.1600-4 |
| `xz` | Make files much smaller, and unpack files that end with .xz or .lzma | 5.8.5-1 | 5.8.5-1 |
| `zed-remote-server` | The server of the editor Zed, to work on projects here from another computer | 1.34.0-2 | 1.34.0-2 |
| `zed` | The editor Zed, for the desktop | – | 1.34.0-1 |

`curl` before 8.24.0-4 and `git` before 2.98.0-4 can damage uploads over HTTPS, so update them with `pkg update`.

Until the end of January 24, 2027, the lists of packages are signed with a [second key](#is-a-file-genuine), which YNIX knows since version
0.10.0. Version 0.9.4 gets its packages from an older address, without what was added here since. With this repository, it
refuses the lists until January 25, or later if they are not signed again by then. To use this repository from then on, enter this as `root`, on a
machine with Arm with `aarch64` in place of `x86_64`:

```sh
mkdir -p /etc/pkg
cat > /etc/pkg/server.toml <<'END'
url = "https://github.com/yvmori1/ynix-release/releases/download/x86_64/packages"
keys = ["5147bcda68fbe43b59512a52adefb915325fe37a7aeca73e3a032a9923f6d6a6"]
END
```

## Is a file genuine?

The lists `packages.signed` and `images.signed` have the hash of each file, and are signed with the key of YNIX. `pkg` checks
this by itself, and installs nothing that does not match. The public key is:

```
5147bcda68fbe43b59512a52adefb915325fe37a7aeca73e3a032a9923f6d6a6
```

Until the end of January 24, 2027 (Toronto time), there is a second key, only for packages. YNIX refuses what it has signed after that:

```
2a6f1e7499c0071255186d35a190ec4ed1dc69966d5f386bbb614243586a2837
```

For an image that you download by hand, compare the SHA-256 with `shasum -a 256 FILE` on a Mac, or `sha256sum FILE` on Linux:

| File of version 0.9.4 | SHA-256 |
| --- | --- |
| `x86_64`: `ynix-0.9.4-stick.img.gz` | `28d0a814180abfb2e063bf050db23230d24df5c0b95b261c53e840ac03399ba7` |
| `x86_64`: `ynix-0.9.4.efi.gz` | `7523045142e0316a2fe34820fc87b2863fd40fd33574dd914343442f41e5e7ec` |
| `x86_64`: `ynix-0.9.4-files.qcow2` | `5478c9a90090c7caa583dbbaa10f6333ce9253304a0ecddb3e20229e1d5fbb5b` |
| `x86_64`: `ynix-0.9.4.tar.gz` | `8324b88fa5bbcfa19a0feb98465093ca2cc2a5fc683abe1d4b164f1e700513cc` |
| `aarch64`: `ynix-0.9.4.efi.gz` | `4e335e9e19ebbe0b0ba0def761acda46104b3c3d5adedceeba25a2a4256f96a5` |
| `aarch64`: `ynix-0.9.4-files.qcow2` | `a2200317625bc2e1229b2abb5c4f4a83100b1c2cff355e38557f14aac277ad56` |
| `aarch64`: `ynix-0.9.4.tar.gz` | `8f4de19e8bd3a87f35b212bf573d12251fb002c2a0a3cbcd1a86f3cf573b1f94` |

A published version never changes. A correction gets a new version.

## Licences and sources

Each package brings the licences of its software in `/usr/share/doc/NAME/LICENSES.gz`, and an image has them in
`/lib/licenses.gz`. For programs of others under the GPL, the releases with `sources` have the source, with our
changes. The file `ynix-VERSION.toml` lists everything that an image contains.
