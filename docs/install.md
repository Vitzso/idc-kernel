<p><a href="../README.md"><b>Project IDC</b></a> &nbsp;/&nbsp; <a href="kernel.md">Kernel</a> &nbsp;·&nbsp; <a href="idc-app.md">idc app</a> &nbsp;·&nbsp; <a href="proton-brain.md">Proton brain</a> &nbsp;·&nbsp; <a href="agent.md">Agent sandbox</a> &nbsp;·&nbsp; <a href="benchmarks.md">Benchmarks</a> &nbsp;·&nbsp; <b>Install</b> &nbsp;·&nbsp; <a href="roadmap.md">Roadmap</a></p>

# Install, fallback, rollback

> [!IMPORTANT]
> **Source code is not public yet.** These steps run from the source repository, which is still private. They are here so you can see what installing looks like.

![The install section of the page](../assets/screenshot-install.png)

`linux-idc` is Arch's `linux` kernel plus the BORE patch and the IDC settings. It installs **next to** the stock `linux` package and does not replace it. The `idc` app is separate: see [idc-app.md](idc-app.md).

## Before the first build

1. Install the build tools:

   ```sh
   sudo pacman -S --needed base-devel bc cpio pahole qemu-system-x86 rustup
   rustup default stable && rustup target add x86_64-unknown-linux-musl
   rustup component add rust-src
   ```

2. Import the two kernel.org signing keys (makepkg checks the kernel source with them):

   ```sh
   gpg --locate-keys torvalds@kernel.org gregkh@kernel.org
   ```

3. **NVIDIA:** the ready-made driver packages only work with the stock `linux` kernel. Install the `-dkms` variant of your driver (for example `nvidia-open-dkms`) and install `linux-idc-headers` together with `linux-idc`. Without them `linux-idc` starts with no GPU driver.

## Build and install

From the repository root, as your normal user:

```sh
make package
sudo pacman -U packaging/linux-idc/linux-idc-*.pkg.tar.zst
```

The build uses all CPU cores; `IDC_MAKEFLAGS=-j4 make package` uses fewer. Installing runs your initramfs hook (mkinitcpio or dracut) and your bootloader hook if you have one.

## Boot entry and fallback

Keep the stock `linux` package installed: it is your fallback.

- **GRUB:** run `sudo grub-mkconfig -o /boot/grub/grub.cfg`. `linux-idc` is then normally the default. To boot the stock kernel, choose "Advanced options for Arch Linux" and the `linux` entry.
- **systemd-boot** (and Limine, rEFInd): copy your existing entry, for example

  ```sh
  sudo cp /boot/loader/entries/arch.conf /boot/loader/entries/arch-idc.conf
  ```

  In the copy, change `title`, set `linux` to `/vmlinuz-linux-idc` and the `initrd` line to `/initramfs-linux-idc.img`. Leave the original entry alone.

After the reboot, `uname -r` should end in `-idc`. If the IDC kernel does not boot, pick the stock entry and remove it as below.

## Remove (rollback)

```sh
sudo pacman -Rns linux-idc linux-idc-headers
```

Then regenerate your bootloader config (for example `grub-mkconfig` as above; on systemd-boot delete the entry you copied). `uname -r` should show the stock kernel again.

## Check it

```sh
idc status
idc proton doctor
```

> [!NOTE]
> The package has been built and boot-tested in QEMU. Booting on a real PC is not confirmed yet.

---

<p align="center"><sub><a href="../README.md">Project IDC</a> · <a href="https://vitzso.github.io/idc-kernel/">live page</a></sub></p>
