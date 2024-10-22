My previous projects have used Allied Vision CSI-2 cameras under Jetpack 4.x/5.x.  As such I've become fairly comfortable with the [Allied Vision repo](https://github.com/amarburg/linux_nvidia_jetson) which combines custom kernel source with help scripts for building and packaging the kernel.

For this project, we are targeting Jetpack 6.x on an Orin Nano baseboard, and as a first step we're interested in integrating the [Vision Components MIPI driver](https://github.com/VC-MIPI-modules/vc_mipi_nvidia).

Just for familiarity, I decided to start with the [Allied Vision driver package for Jetpack 6.x](https://github.com/alliedvision/alvium-jetson-driver-release).  It turns out it's not quite as mature as the Jetpack 5.x package but it still provided a starting point.

Jetpack 6.x now uses out-of-tree (OOT) module builds.  Essentially, you can build kernel modules without having to build the full kernel.  The OOT kernel module source can be found in the Jetpack "public_sources" at `Linux_for_Tegra/sources/kernel_oot_modules_src.tbz2`.   The "stock" NVidia source includes four separate trees: `nvidia-nvgpu`, `nvidia-nvethernetrm`, `nvidia-hwpm` and `nvidia-oot`.

The Allied Vision package is essentially a meta-repo which includes each of those four trees as a sub-module.   The `nvidia-oot` submodule then includes [AVT's custom changes](https://github.com/alliedvision/nvidia-oot) to the video modules, as well as [Allied's custom driver](https://github.com/alliedvision/alvium-csi2-driver).   I don't think the Allied copies of the other three trees are modified from Nvidia's upstream.

AVT then includes a top-level makefile and instructions for building everything.

