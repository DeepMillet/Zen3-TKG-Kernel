# Zen3-TKG-Kernel

# 🚀 Custom Arch Linux Kernel: TKG-BORE (Zen 3 Optimized)

A high-performance, custom-compiled Linux kernel for Arch-based distributions. Strictly optimized for AMD Zen 3 architecture (Ryzen 5000 series) to deliver maximum desktop responsiveness and raw gaming performance.

## ⚙️ Core Enhancements
* **Scheduler:** BORE (Burst-Oriented Response Enhancer) for zero-lag input and ultra-low latency under heavy loads.
* **Architecture:** Targeted explicitly for `x86_64` **AMD Zen 3** instructions.
* **Preemption:** Preemptible Kernel (Low-Latency Desktop) active.
* **Timer Frequency:** 1000 HZ ticks for a fluid UI and optimized frame pacing.
* **Graphics:** Nouveau disabled at the kernel level; built for proprietary `nvidia-dkms`.

## 📦 Installation (Arch / EndeavourOS / Manjaro / Artix)
Download the `.pkg.tar.zst` artifacts from the **Releases** tab and install them locally via pacman:

```bash
sudo pacman -U linux619-tkg-bore-*.pkg.tar.zst linux619-tkg-bore-headers-*.pkg.tar.zst


If you are running an NVIDIA GPU, you must use nvidia-dkms to build the drivers for this custom kernel. The standard nvidia package will not work.

sudo pacman -S dkms nvidia-dkms

Force compile if it doesn't build automatically

sudo dkms autoinstall -k 6.19.6-273-tkg-bore

Note: To prevent black screens on boot, ensure nvidia-drm.modeset=1 is added to GRUB_CMDLINE_LINUX_DEFAULT in your /etc/default/grub config.

