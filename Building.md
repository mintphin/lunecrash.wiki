This guide will teach you how to build your own version of Lunecrash.

1. Install `git`, `ccache`, `gcc` and `make`
2. Create the folder `toolchains` in your home directory
3. Download the [proton_clang](https://github.com/kdrag0n/proton-clang-build/releases) and [Linaro](https://releases.linaro.org/components/toolchain/binaries/7.4-2019.02/aarch64-linux-gnu/gcc-linaro-7.4.1-2019.02-x86_64_aarch64-linux-gnu.tar.xz) crosscompilers and uncompress them in `toolchains`
4. Clone Lunecrash with `git clone https://github.com/mintphin/lunecrash`. If the download is too large, you can set the flag `--depth=1`.
5. Do the desired modifications (optional)
6. Modify `make_kerna_clang.sh` so it points to your crosscompilers.
7. Start building by running `make_kerna_clang.sh` on a terminal.
8. Once it's done you will find the resulting zip file in `output/Als-Lunecrash-XXXXXXXX-XXXX.zip` and in `output/arch/arm64/boot/dtbo.img`