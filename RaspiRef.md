* [ARM support on Rust](#arm-support-on-rust)
* [Crosscompiling for armv6](#crosscompiling-for-armv6)
* [Docker container with ARM image](#docker-container-with-arm-image)
* [Using balena.io](#balena)
* [Using QEMU](#qemu)
* [Other resources](#other-resources)

### ARM support on Rust

Rust ARM/ARM64 platform support: https://forge.rust-lang.org/platform-support.html#tier-2

Raspberry Models and CPU arch:

| model | arch | CPU | rustc target |
| - | - | - | - |
| Raspi Model 1 B+ | ARMv6Z (32-bit) | 1core 700 Mhz | arm-unknown-linux-gnueabi <br /> arm-unknown-linux-musleabi |
| Raspi Model 2 B+ | ARMv7-A (32-bit) | 4core 900 Mhz | armv7-unknown-linux-gnueabihf <br /> armv7-unknown-linux-musleabihf |
| Raspi Model 2 B+ v1.2 | ARMv8-A (64/32-bit) | 4core 900 Mhz | armv7-unknown-linux-gnueabihf <br /> armv7-unknown-linux-musleabihf |
| Raspi Model 3 B (any) | ARMv8-A (64/32-bit) | 4core 1.2~1.4 Ghz | armv7-unknown-linux-gnueabihf <br /> armv7-unknown-linux-musleabihf |

Note: Raspian is still 32-bit only

Note 2: _[musl](https://wiki.musl-libc.org/functional-differences-from-glibc.html)_ targets are an alternate implementation of the _glib_.

Rust Docker images for x86-64 and ARM/ARM64 as well:
- https://hub.docker.com/_/rust/ (stable only, no nightly)
- `liuchong/rustup:nightly` x86-64 (369 MB)
- `shepmaster/rust-nightly` x86-64 (764 MB)
- `rustlang/rust:nightly` x86-64 (562 MB)
- `rustlang/rust:nightly-slim` x86-64 (300 MB)
- `marcust/jessie-armhf-rust:nightly` ARMHF (358 MB) (latest is `jessie`)
- `petrusv/rpi-raspbian-rust:nightly` ARMV7 (174 MB) (see [here](https://github.com/petrus-v/electronic_playground/tree/master/docker-rpi/raspbian/rust) to rebuild a more recent nightly)
- `arm32v7/rust` ARMV7 (stable) [maybe nightly too](https://github.com/rust-lang/docker-rust/issues/14#issuecomment-438920406)
- [Images from balena.io](https://www.balena.io/docs/reference/base-images/base-images)

### Crosscompiling for armv6

#### Add the target

`$ rustup target add arm-unknown-linux-gnueabi`

```
$ cat ~/.cargo/config
[target.arm-unknown-linux-gnueabi]
linker = "arm-linux-gnueabi-gcc"
```
`$ sudo apt install gcc-arm-linux-gnueabi`

Theoretically also the target `arm-unknown-linux-gnueabihf` should work for Raspi model 1, but it doesn't (search this document for "Illegal instruction").

Possibly some problems on the Debian crosscompile toolchain?

#### Build for the target

compile cmd:

`$ PKG_CONFIG_ALLOW_CROSS=1 cargo build --target=arm-unknown-linux-gnueabi`

Can remove `--target=arm-unknown-linux-gnueabi` if we have:
```
$ cat ~/.cargo/config
[target.arm-unknown-linux-gnueabi]
linker = "arm-linux-gnueabi-gcc"
```

#### Error: cannot compile due to missing libssl-dev
```
[main]     failed to run custom build command for `openssl-sys v0.9.40`
[main]     process didn't exit successfully: `/app/target/release/build/openssl-sys-8483e256e6c3aeda/build-script-main` (exit code: 101)
[main]     --- stdout
[main]     cargo:rerun-if-env-changed=ARMV7_UNKNOWN_LINUX_GNUEABIHF_OPENSSL_LIB_DIR
[main]     cargo:rerun-if-env-changed=OPENSSL_LIB_DIR
[main]     cargo:rerun-if-env-changed=ARMV7_UNKNOWN_LINUX_GNUEABIHF_OPENSSL_INCLUDE_DIR
[main]     cargo:rerun-if-env-changed=OPENSSL_INCLUDE_DIR
[main]     cargo:rerun-if-env-changed=ARMV7_UNKNOWN_LINUX_GNUEABIHF_OPENSSL_DIR
[main]     cargo:rerun-if-env-changed=OPENSSL_DIR
[main]     run pkg_config fail: "Failed to run `\"pkg-config\" \"--libs\" \"--cflags\" \"openssl\"`: No such file or directory (os error 2)"
```

#### Solution

(not sure) Install `libssl-dev`

Compile openssl for ARM

Notice: `openssl-1.0.2q` does not match the version on the Raspi, `openssl-1.1.1b` seems to work.

``` bash
wget https://www.openssl.org/source/openssl-1.0.xx.tar.gz
tar xzf openssl-1.0.xx.tar.gz
export MACHINE=arm ARCH=arm CC=arm-linux-gnueabi-gcc
cd openssl-1.0.xx && ./config shared && make
export OPENSSL_LIB_DIR=/tmp/openssl-1.0.xx
export OPENSSL_INCLUDE_DIR=/tmp/openssl-1.0.xx/include
```

source: https://stackoverflow.com/a/37378989

#### Error: Cannot link to sqlite3
```
  = note: /usr/lib/gcc-cross/arm-linux-gnueabihf/8/../../../../arm-linux-gnueabihf/bin/ld: cannot find -lsqlite3
          collect2: error: ld returned 1 exit status
```

#### Solution

Ensure you have `libsqlite3-dev` installed

#### Error: Cannot choose libsqlite3-sys crate at compile time
```
package `libsqlite3-sys v0.9.1`
    ... which is depended on by `diesel v1.3.3`
    ... which is depended on by `open-taffeta v0.1.0 (/home/jman/Projects/rust/open-taffeta)`
links to native library `sqlite3`
```

#### Solution

Pin a [specific version](https://stackoverflow.com/questions/49385326/how-do-i-fix-mismatching-dependencies-in-my-cargo-file-to-work-around-native-lib) of sqlite3-sys crate to be locally compiled:
```
[dependencies.libsqlite3-sys]
version = "0.9.1"
features = ["bundled"]
```

#### Error: GLIBC on host does not match Raspian
```
# ./open_taffeta_bin
./open_taffeta_bin: /usr/lib/libc.so.6: version `GLIBC_2.28' not found (required by ./open_taffeta_bin)

$ lsb_release -a
No LSB modules are available.
Distributor ID: Raspbian
Description:    Raspbian GNU/Linux 9.4 (stretch)
Release:        9.4
Codename:       stretch

$ uname -a
Linux raspberrypi 4.14.79+ #1159 Sun Nov 4 17:28:08 GMT 2018 armv6l GNU/Linux
```

#### Solution

Upgrade the Raspi to debian buster:
```
$ cat /etc/apt/sources.list
deb http://raspbian.raspberrypi.org/raspbian/ buster main contrib non-free rpi
deb http://raspbian.raspberrypi.org/raspbian/ stretch main contrib non-free rpi

$ sudo apt dist-upgrade && apt upgrade
```

#### The Raspian image does not have free space: make some room (~2.2gb)
```
sudo apt purge wolfram-engine scratch* minecraft-pi sonic-pi dillo gpicview libreoffice* squeak-* qjackctl epiphany-* chromium-* vlc-* geany* greenfoot nodered smartsim bluej claws-* sense-*
sudo apt-get clean
sudo apt-get autoremove
```

#### Error: crosscompiled binary does work on target Raspi model 1

Crosscompiling target `arm-unknown-linux-gnueabihf` does not work on Raspi model 1, but it should!

```
$ ./open_taffeta_bin
Illegal instruction
```

#### Solution

None that I know of. As a workaround, choose the other armv6 target `arm-unknown-linux-gnueabi` (minus the `-hf` part).

#### Problem: compiling takes ages!

#### Solution

Crosscompile. Buy a faster Raspi model :^)

### Docker container with ARM image

Must run on the raspi.

`https://hub.docker.com/u/armhfbuild` doesn't have anything recent

Image `FROM marcust/jessie-armhf-rust:nightly` does not work on Linux host:
`standard_init_linux.go:190: exec user process caused "exec format error"`

([source](https://forums.docker.com/t/standard-init-linux-go-190-exec-user-process-caused-exec-format-error/49368))

Tried installing Docker for `armhf` arch: https://docs.docker.com/install/linux/docker-ce/debian/

Test container: `sudo docker run armhf/hello-world`

Test also this: `sudo docker run -ti arm32v6/alpine:3.5 date`

#### Error: cannot run Docker at all
```
$ docker
Illegal instruction
```

#### Solution

WTF, none. Docker CE does not work for `armhf` target?

### Balena

- Workflow:
  - Install a Raspi image that autoconnects to the webpanel
  - Add a remote to the repo on branch `balena`
  - push to repo -> trigger image building and deploy the artifact on the device

- Images are tailored for the network the device is in: you move the device in another place, you need to reflash the SD card.

- Also a new flash SD for every application ??

- Build is pretty slow:
```
[Info]     ┌─────────┬────────────┬───────────────────────┐
[Info]     │ Service │ Image Size │ Build Time            │
[Info]     ├─────────┼────────────┼───────────────────────┤
[Info]     │ main    │ 834.58 MB  │ 13 minutes, 7 seconds │
[Info]     └─────────┴────────────┴───────────────────────┘
[Info]     Build finished in 13 minutes, 56 seconds
```

- Doesn't seem to work, at least on RPi Model 1.
  - `balena login`
  - `balena devices`
  - `balena logs <UUID>`

### QEMU

slow as real hardware. Acceleration (KVM) does not apply on ARM.

```
$ sudo apt install qemu-system arm bridge ...
```

Then clone this script: https://ownyourbits.com/2017/02/06/raspbian-on-qemu-with-network-access/
(it's broken on recent ubuntu, need to comment come code)

The images `2018-11-13-raspbian-stretch-lite.img` and `2018-11-13-raspbian-stretch-full.img` dont have free space to install anything (see above on how to make room).

Trying to expand the raspian image (`/` partition)
```
export IMG=2018-11-13-raspbian-stretch-lite.img
# check partitions, note starting poitn
sudo fdisk -l $IMG
export START=98304
# mount partition on loopback
sudo losetup /dev/loop0 $IMG -o $(($START*512))
# resize partition (only shrink)
sudo gparted /dev/loop0

# error
sudo resize2fs $IMG
sudo e2fsck $IMG
```

maybe check here:

https://www.elinux.org/RPi_Resize_Flash_Partitions#Expand_the_partition

### Other resources:

- [A blog post on crosscompiling](https://blog.rust-lang.org/2016/05/13/rustup.html)

- [xcompiling for Raspberry Pi target](https://hackernoon.com/compiling-rust-for-the-raspberry-pi-49fdcd7df658?gi=3c0636c58ea7)
  - Easy for a "hello, world" project; a project with dependencies, not so much.

- [A "Rustberry PI" playground project](https://github.com/gferon/rustberrypi-playground). Especially interesting the `.travis.yml` Ci file.

- [A guide on crosscompiling](https://github.com/japaric/rust-cross)

- [x] [balena.io free infrastucture for xcompiling](https://www.balena.io/docs/learn/getting-started/raspberrypi3/rust)

- [ ] [Crosscompiling on TravisCI?](https://users.rust-lang.org/t/compilation-server/16250)

- [x] Update Raspi to [debian buster](https://code.overdrivenetworks.com/blog/2018/07/debian-buster-on-a-raspberry-pi-3-model-b-plus/). Updates the glibc from 2.24 to 2.28, solves the GLIB_C linking problem.

- [x] Regarding the location of Dockerfile, run.sh, build.sh etc, they are normally in the root of the repository (so that you don’t need to go one level up, and then descend into another directory)

- [x] The creator of the repository would need to explicitly build it on armel, armv6hf and armv7hf architectures. The official rust docker images support ARM as well: https://hub.docker.com/_/rust/ (check out the Supported architectures section), these should be fairly portable between your amd64 architecture and a raspi. You would need to compile stuff on a raspi, which may or may not take a long time. it’s probably a good idea to use the official images rather than the ones created by @liuchong anyway.
  - Official channel doesn't release nightly images, which unfortunately we need. See on the wiki the list of nightly docker images for ARM* arch.

- [ ] [Virtualize ARM toolchain into Vagrant to keep the host system clean](https://medium.com/@wizofe/cross-compiling-rust-for-arm-e-g-raspberry-pi-using-any-os-11711ebfc52b)
