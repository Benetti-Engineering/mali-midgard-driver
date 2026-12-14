# Mali Midgard kernel driver

This is the Arm Mali Midgard kbase kernel driver, release `r18p0-01rel0`,
taken from the [Rockchip Linux kernel](https://github.com/rockchip-linux/kernel)
(`drivers/gpu/arm/midgard`, branch `develop-6.12`) and modified to build
as an external module against mainline kernels.

It exposes the `/dev/mali0` device for the proprietary Rockchip Mali
userspace libraries for the Mali-T760 (RK3288) and Mali-T860 (RK3399),
release r18p0 (and r14p0).

Rockchip changed the user/kernel interface of this release (16-bit atom
numbers, 512 atoms per context), so although it reports the same 10.6
version, these libraries do not work with other r18p0-era Midgard
drivers, and other libraries do not work with this driver.

## Changes compared to the Rockchip kernel

- The Rockchip vendor kernel hooks (OPP selection, system monitor) are
  only used when `CONFIG_ROCKCHIP_OPP` is enabled.
- The generic `devicetree` platform is the default for out-of-tree
  builds. It enables the GPU clock and the `mali` supply, which only
  the Rockchip platform code did.
- The mainline device trees are supported: `arm,mali-t*` compatibles,
  lower case interrupt names, unnamed clock, OPP table of the GPU node,
  devfreq without a power model.
- Compatibility with Linux 6.13 to 7.3.

The kernel tree layout is kept, to make it easy to compare with and to
update from the Rockchip kernel.

## Status

Build-tested with Linux 7.3 on arm and arm64. Tested on an Asus Tinker
Board (RK3288, Mali-T760) with Linux 7.3 and the Rockchip r18p0 GBM
library: `glmark2-es2-drm` renders and devfreq scales the GPU clock.

Known problem: the board hung once during a complete `glmark2-es2-drm`
run; short runs are fine. The cause is not known yet.

## Kernel configuration

The mainline DRM driver for the same GPUs (`CONFIG_DRM_PANFROST`) must be
disabled or not loaded, as it binds to the same device tree node.
`CONFIG_PM_DEVFREQ` and `CONFIG_DEVFREQ_GOV_SIMPLE_ONDEMAND` are needed
for frequency scaling.

## Device tree

The mainline device tree binding is used: [arm,mali-midgard.yaml](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/Documentation/devicetree/bindings/gpu/arm,mali-midgard.yaml).

## Build and installation

```
make KDIR=<linux build directory> ARCH=<arm|arm64> CROSS_COMPILE=<prefix>
make KDIR=<linux build directory> INSTALL_MOD_PATH=<target directory> modules_install
```

The module is `midgard_kbase.ko`.

## License

GPL-2.0, see `LICENSE`.
