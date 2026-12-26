# DISPLAYMODULE
DIY HDMI output for OpenWRT One on mikroBUS socket using spi2hdmi module

# DISPLAYMODULE — OpenWrt One SPI2HDMI Display Bridge (`640×480` RGB565)

Run a **Sipeed SPI2HDMI** (Gowin FPGA MIPI-DBI to HDMI bridge) on the **OpenWrt One** (`MediaTek MT7981B` / Filogic 820) via its mikroBUS header at **640×480 @ 16-bit RGB565**.

## Architecture Overview

1. **`vfb-simple.ko` (Kernel Module):** Creates a self-contained `/dev/fb0` (`640×480` 16-bit RGB565) virtual framebuffer in system RAM.
2. **`spi2hdmi-bridge` (Userspace Daemon):** Memory-maps `/dev/fb0`, detects dirty 16-scanline bands (`20,480` bytes each, staying under the MT7981 32 KB DMA limit), byte-swaps little-endian RGB565 to big-endian SPI format, and transmits each band with explicit `0x2A`/`0x2B` windows over `/dev/spidev2.0` while driving Data/Command (`D/C`) via `/dev/gpiochip0`.

## Hardware Wiring (OpenWrt One mikroBUS → Sipeed SPI2HDMI)

| Sipeed SPI2HDMI Pin | OpenWrt One mikroBUS Pin | MT7981B Function | Notes |
| :--- | :--- | :--- | :--- |
| **5V** | **5V** | 5V Power | Powers the SPI2HDMI FPGA board |
| **GND** | **GND** | Ground | Common ground reference |
| **SCK** | **SCK** | `SPI1_CLK` | SPI Clock (`30 MHz` active transfer speed) |
| **IO0** | **MOSI** | `SPI1_MOSI` | SPI Data Out (Master Out, Slave In) |
| **CS** | **CS** | `SPI1_CS` | SPI Chip Select (Active Low) |
| **IO1** | **INT** | `GPIO 10` | Data/Command (`0` = Command, `1` = Data) |
| **IO3** | **GND** | Ground | **Must be tied to GND** to select 4-wire SPI mode |
| **RST** | **RST** *(Optional)* | `GPIO 2` | Connected to mikroBUS RST (left high-Z/unused in initial build) |

## Step 1: Clone OpenWrt & Install Feeds

```bash
git clone https://github.com/openwrt/openwrt.git
cd openwrt
git checkout v25.12.7

./scripts/feeds update -a
./scripts/feeds install -a
```

## Step 2: Add the Device Tree Overlay (`.dtso`)

```bash
mkdir -p target/linux/mediatek/dts

cat << 'EOF' > target/linux/mediatek/dts/mt7981b-openwrt-one-mikrobus-spidev.dtso
// SPDX-License-Identifier: GPL-2.0-or-later OR MIT
/*
 * Copyright (C) 2026
 * Author: Mark Birss <mark.birss@gmail.com>
 */

/dts-v1/;
/plugin/;

/ {
        compatible = "openwrt,one", "mediatek,mt7981";

        fragment@0 {
                target = <&spi1>;
                __overlay__ {
                        status = "okay";

                        spidev@0 {
                                compatible = "silabs,si3210";
                                reg = <0>;
                                #address-cells = <1>;
                                #size-cells = <0>;
                                spi-max-frequency = <52000000>;
                        };
                };
        };
};
EOF
```

## Step 3: Create the `vfb-simple` Virtual Framebuffer Kernel Package

*(Uses `sed -i 's/^    /\t/'` so GNU Make recipe tabs and `$(...)` variables stay intact when copying from a browser).*

```bash
mkdir -p package/kernel/vfb-simple/src

cat << 'EOF' > package/kernel/vfb-simple/Makefile
include \$(TOPDIR)/rules.mk
include \$(INCLUDE_DIR)/kernel.mk

PKG_NAME:=vfb-simple
PKG_RELEASE:=1

include \$(INCLUDE_DIR)/package.mk

define KernelPackage/vfb-simple
  SUBMENU:=Video Support
  TITLE:=Simple 640x480 RGB565 Virtual Framebuffer
  DEPENDS:=+kmod-fb
  FILES:=\$(PKG_BUILD_DIR)/vfb_simple.ko
  AUTOLOAD:=\$(call AutoLoad,80,vfb_simple)
endef

define Build/Prepare
    mkdir -p \$(PKG_BUILD_DIR)
    $(CP) ./src/* (PKG_BUILD_DIR)/
endef

define Build/Compile
    \$(KERNEL_MAKE) M="\)(PKG_BUILD_DIR)" modules
endef

$(eval $(call KernelPackage,vfb-simple))
EOF
sed -i 's/^    /\t/' package/kernel/vfb-simple/Makefile

echo "obj-m += vfb_simple.o" > package/kernel/vfb-simple/src/Makefile

cat << 'EOF' > package/kernel/vfb-simple/src/vfb_simple.c
#include <linux/module.h>
#include <linux/fb.h>
#include <linux/vmalloc.h>
#include <linux/mm.h>
#include <linux/uaccess.h>

#define VFB_WIDTH  640
#define VFB_HEIGHT 480
#define VFB_BPP    16
#define VFB_SIZE   PAGE_ALIGN(VFB_WIDTH * VFB_HEIGHT * (VFB_BPP / 8))

static struct fb_info *info;
static void *vmem;
static u32 pseudo_palette[16];

static struct fb_var_screeninfo vfb_var = {
	.xres = VFB_WIDTH,
	.yres = VFB_HEIGHT,
	.xres_virtual = VFB_WIDTH,
	.yres_virtual = VFB_HEIGHT,
	.bits_per_pixel = VFB_BPP,
	.red   = { .offset = 11, .length = 5 },
	.green = { .offset = 5,  .length = 6 },
	.blue  = { .offset = 0,  .length = 5 },
	.activate = FB_ACTIVATE_NOW,
};

static struct fb_fix_screeninfo vfb_fix = {
	.id = "displaymodule_fb",
	.type = FB_TYPE_PACKED_PIXELS,
	.visual = FB_VISUAL_TRUECOLOR,
	.line_length = VFB_WIDTH * (VFB_BPP / 8),
	.smem_len = VFB_SIZE,
	.accel = FB_ACCEL_NONE,
};

static ssize_t vfb_read(struct fb_info *fb, char __user *buf,
			size_t count, loff_t *ppos)
{
	unsigned long p = *ppos;
	if (p >= VFB_SIZE)
		return 0;
	if (count > VFB_SIZE - p)
		count = VFB_SIZE - p;
	if (copy_to_user(buf, (char *)vmem + p, count))
		return -EFAULT;
	*ppos += count;
	return count;
}

static ssize_t vfb_write(struct fb_info *fb, const char __user *buf,
			 size_t count, loff_t *ppos)
{
	unsigned long p = *ppos;
	if (p >= VFB_SIZE)
		return -ENOSPC;
	if (count > VFB_SIZE - p)
		count = VFB_SIZE - p;
	if (copy_from_user((char *)vmem + p, buf, count))
		return -EFAULT;
	*ppos += count;
	return count;
}

static int vfb_setcolreg(unsigned regno, unsigned red, unsigned green,
			 unsigned blue, unsigned transp, struct fb_info *fb)
{
	if (regno >= 16)
		return -EINVAL;
	((u32 *)fb->pseudo_palette)[regno] =
		((red >> 11) << 11) | ((green >> 10) << 5) | (blue >> 11);
	return 0;
}

static int vfb_mmap(struct fb_info *fb, struct vm_area_struct *vma)
{
	return remap_vmalloc_range(vma, (void *)fb->screen_base, vma->vm_pgoff);
}

static const struct fb_ops vfb_ops = {
	.owner        = THIS_MODULE,
	.fb_read      = vfb_read,
	.fb_write     = vfb_write,
	.fb_setcolreg = vfb_setcolreg,
	.fb_mmap      = vfb_mmap,
};

static int __init vfb_init(void)
{
	vmem = vmalloc_user(VFB_SIZE);
	if (!vmem)
		return -ENOMEM;

	info = framebuffer_alloc(0, NULL);
	if (!info) {
		vfree(vmem);
		return -ENOMEM;
	}

	info->screen_base = (char __iomem *)vmem;
	info->screen_size = VFB_SIZE;
	info->fbops = &vfb_ops;
	info->var = vfb_var;
	info->fix = vfb_fix;
	info->pseudo_palette = pseudo_palette;

	if (register_framebuffer(info) < 0) {
		framebuffer_release(info);
		vfree(vmem);
		return -EINVAL;
	}

	pr_info("DISPLAYMODULE: registered /dev/fb%d (%dx%d RGB565)\n",
		info->node, VFB_WIDTH, VFB_HEIGHT);
	return 0;
}

static void __exit vfb_exit(void)
{
	unregister_framebuffer(info);
	framebuffer_release(info);
	vfree(vmem);
}

module_init(vfb_init);
module_exit(vfb_exit);
MODULE_LICENSE("GPL");
EOF
```

## Step 4: Create the `spi2hdmi-bridge` Userspace Package & Service

```bash
mkdir -p package/utils/spi2hdmi-bridge/src package/utils/spi2hdmi-bridge/files

cat << 'EOF' > package/utils/spi2hdmi-bridge/Makefile
include \$(TOPDIR)/rules.mk

PKG_NAME:=spi2hdmi-bridge
PKG_RELEASE:=1

include \$(INCLUDE_DIR)/package.mk

define Package/spi2hdmi-bridge
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Windowed SPI2HDMI Framebuffer Bridge
  DEPENDS:=+kmod-spi-dev +kmod-vfb-simple
endef

define Build/Prepare
    mkdir -p \$(PKG_BUILD_DIR)
    $(CP) ./src/* (PKG_BUILD_DIR)/
endef

define Build/Compile
    \$(TARGET_CC)\)$(TARGET_CFLAGS) -O2 \$(PKG_BUILD_DIR)/spi2hdmi_bridge.c -o\)(PKG_BUILD_DIR)/spi2hdmi-bridge
endef

define Package/spi2hdmi-bridge/install
    \$(INSTALL_DIR) \$(1)/usr/sbin
    \$(INSTALL_BIN)\)(PKG_BUILD_DIR)/spi2hdmi-bridge \$(1)/usr/sbin/
    \$(INSTALL_DIR) \$(1)/etc/init.d
    \$(INSTALL_BIN) ./files/spi2hdmi.init \$(1)/etc/init.d/spi2hdmi
endef

$(eval $(call BuildPackage,spi2hdmi-bridge))
EOF

```

```
sed -i 's/^    /\t/' package/utils/spi2hdmi-bridge/Makefile

cat << 'EOF' > package/utils/spi2hdmi-bridge/src/spi2hdmi_bridge.c
#include <fcntl.h>
#include <linux/gpio.h>
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

#define W 640
#define H 480
#define BAND_LINES 16 /* 16 * 1280 = 20,480 bytes (< 32KB MT7981 DMA & spidev bufsiz) */
#define DC_GPIO_LINE 10
#define SPI_SPEED 30000000

static int spi_fd, dc_line_fd;

static void dc_set(uint8_t val)
{
	struct gpiohandle_data data = { .values = { val } };
	ioctl(dc_line_fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
}

static void spi_write_buf(const uint8_t *buf, size_t len)
{
	struct spi_ioc_transfer tr = {
		.tx_buf = (unsigned long)buf,
		.len = len,
		.speed_hz = SPI_SPEED,
		.bits_per_word = 8,
	};
	ioctl(spi_fd, SPI_IOC_MESSAGE(1), &tr);
}

static void send_cmd(uint8_t cmd, const uint8_t *data, size_t len)
{
	dc_set(0);
	spi_write_buf(&cmd, 1);
	if (len > 0) {
		dc_set(1);
		spi_write_buf(data, len);
	}
}

int main(int argc, char **argv)
{
	const char *spi_dev = (argc > 1) ? argv[1] : "/dev/spidev2.0";
	const char *fb_dev  = (argc > 2) ? argv[2] : "/dev/fb0";

	int chip_fd = open("/dev/gpiochip0", O_RDWR);
	if (chip_fd < 0) {
		perror("open /dev/gpiochip0");
		return 1;
	}

	struct gpiohandle_request req;
	memset(&req, 0, sizeof(req));
	req.lineoffsets[0] = DC_GPIO_LINE;
	req.flags = GPIOHANDLE_REQUEST_OUTPUT;
	req.lines = 1;
	strcpy(req.consumer_label, "spi2hdmi-dc");

	if (ioctl(chip_fd, GPIO_GET_LINEHANDLE_IOCTL, &req) < 0) {
		perror("GPIO_GET_LINEHANDLE_IOCTL");
		return 1;
	}
	dc_line_fd = req.fd;
	close(chip_fd);

	spi_fd = open(spi_dev, O_RDWR);
	if (spi_fd < 0) {
		perror("open spidev");
		return 1;
	}

	uint8_t mode = 0, bits = 8;
	uint32_t speed = SPI_SPEED;
	ioctl(spi_fd, SPI_IOC_WR_MODE, &mode);
	ioctl(spi_fd, SPI_IOC_WR_BITS_PER_WORD, &bits);
	ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

	/* Init Sipeed SPI2HDMI: 1x zoom (640x480), RGB565, Display ON */
	uint8_t zoom = 0x01, fmt = 0x55;
	send_cmd(0x88, &zoom, 1);
	send_cmd(0x3A, &fmt, 1);
	send_cmd(0x29, NULL, 0);

	int fb_fd = open(fb_dev, O_RDONLY);
	if (fb_fd < 0) {
		perror("open framebuffer");
		return 1;
	}

	size_t fb_bytes = W * H * 2;
	uint8_t *fb = mmap(NULL, fb_bytes, PROT_READ, MAP_SHARED, fb_fd, 0);
	uint8_t *shadow = calloc(1, fb_bytes);
	uint8_t *band_buf = malloc(BAND_LINES * W * 2);

	/* Force initial full-screen draw */
	memset(shadow, 0xFF, fb_bytes);

	while (1) {
		for (int y = 0; y < H; y += BAND_LINES) {
			size_t offset = y * W * 2;
			size_t chunk  = BAND_LINES * W * 2;

			if (memcmp(fb + offset, shadow + offset, chunk) == 0)
				continue;

			memcpy(shadow + offset, fb + offset, chunk);

			/* Byte-swap RGB565 little-endian -> big-endian for SPI2HDMI */
			const uint16_t *src = (const uint16_t *)(shadow + offset);
			uint16_t *dst = (uint16_t *)band_buf;
			for (size_t i = 0; i < (chunk / 2); i++)
				dst[i] = __builtin_bswap16(src[i]);

			uint8_t caset[4] = { 0, 0, (W - 1) >> 8, (W - 1) & 0xFF };
			uint8_t raset[4] = { y >> 8, y & 0xFF, (y + BAND_LINES - 1) >> 8, (y + BAND_LINES - 1) & 0xFF };
			uint8_t ramwr = 0x2C;

			send_cmd(0x2A, caset, 4);
			send_cmd(0x2B, raset, 4);
			dc_set(0);
			spi_write_buf(&ramwr, 1);
			dc_set(1);
			spi_write_buf(band_buf, chunk);
		}
		usleep(20000); /* 50 Hz poll */
	}
	return 0;
}
EOF


cat << 'EOF' > package/utils/spi2hdmi-bridge/files/spi2hdmi.init
#!/bin/sh /etc/rc.common

START=95
USE_PROCD=1

start_service() {
	procd_open_instance
	procd_set_param command /usr/sbin/spi2hdmi-bridge /dev/spidev2.0 /dev/fb0
	procd_set_param respawn
	procd_close_instance
}
EOF
chmod +x package/utils/spi2hdmi-bridge/files/spi2hdmi.init
```

```
cat << 'EOF' > package/kernel/vfb-simple/Makefile
include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk

PKG_NAME:=vfb-simple
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define KernelPackage/vfb-simple
  SUBMENU:=Video Support
  TITLE:=Simple 640x480 RGB565 Virtual Framebuffer
  DEPENDS:=+kmod-fb
  FILES:=$(PKG_BUILD_DIR)/vfb_simple.ko
  AUTOLOAD:=$(call AutoLoad,80,vfb_simple)
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
	$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" modules
endef

$(eval $(call KernelPackage,vfb-simple))
EOF
sed -i 's/^    /\t/' package/kernel/vfb-simple/Makefile

cat << 'EOF' > package/utils/spi2hdmi-bridge/Makefile
include $(TOPDIR)/rules.mk

PKG_NAME:=spi2hdmi-bridge
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/spi2hdmi-bridge
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Windowed SPI2HDMI Framebuffer Bridge
  DEPENDS:=+kmod-spi-dev +kmod-vfb-simple
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
	$(TARGET_CC) $(TARGET_CFLAGS) -O2 $(PKG_BUILD_DIR)/spi2hdmi_bridge.c -o $(PKG_BUILD_DIR)/spi2hdmi-bridge
endef

define Package/spi2hdmi-bridge/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/spi2hdmi-bridge $(1)/usr/sbin/
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/spi2hdmi.init $(1)/etc/init.d/spi2hdmi
endef

$(eval $(call BuildPackage,spi2hdmi-bridge))
EOF
sed -i 's/^    /\t/' package/utils/spi2hdmi-bridge/Makefile

```

## Step 5: Enable Display Support, Configure Target & Build Image

1. Run `make menuconfig` and set the target profile:
   * **Target System:** `MediaTek ARM`
   * **Subtarget:** `Filogic 8x0 (MT798x)`
   * **Target Profile:** `OpenWrt One`
   * **Global build settings:** `[*] Enable display support` (`CONFIG_DISPLAY_SUPPORT=y`)
2. Enable `CONFIG_DISPLAY_SUPPORT=y` and refresh OpenWrt's package cache so `kmod-vfb-simple` and `spi2hdmi-bridge` are picked up:

```bash
cat << 'EOF' >> .config
CONFIG_DISPLAY_SUPPORT=y
CONFIG_PACKAGE_kmod-spi-dev=y
CONFIG_PACKAGE_kmod-fb=y
CONFIG_PACKAGE_kmod-vfb-simple=y
CONFIG_PACKAGE_spi2hdmi-bridge=y
EOF

rm -rf tmp/.packageinfo tmp/info logs/
make defconfig
```

3. Verify the symbols are active in `.config` (or confirm `<*> kmod-vfb-simple` under **Kernel modules → Video Support** in `make menuconfig`):

```bash
grep -E "CONFIG_(DISPLAY_SUPPORT|PACKAGE_kmod-vfb-simple|PACKAGE_spi2hdmi-bridge)" .config
```

4. Download sources and build the image:

```bash
make download -j$(nproc)
make -j$(nproc) V=s
```

## Step 6: Deploy & Test on the OpenWrt One

Flash the compiled `sysupgrade` image from `bin/targets/mediatek/filogic/`, or push updated binaries directly to a running OpenWrt One over SSH:

```bash
scp build_dir/target-aarch64-openwrt-linux-musl_musl/spi2hdmi-bridge/spi2hdmi-bridge root@192.168.1.1:/usr/sbin/spi2hdmi-bridge
scp build_dir/target-aarch64-openwrt-linux-musl_musl/linux-mediatek_filogic/vfb-simple/vfb_simple.ko root@192.168.1.1:/lib/modules/\$(uname -r)/
```

Power-cycle the SPI2HDMI 5V line once after flashing, then verify over serial console or SSH:

```sh
ls -l /dev/spidev2.0 /dev/fb0
cat /sys/class/graphics/fb0/virtual_size
ps | grep spi2hdmi-bridge

# Full-screen solid white (614,400 bytes)
dd if=/dev/zero bs=614400 count=1 | tr '\000' '\377' > /dev/fb0

# Clear back to solid black
dd if=/dev/zero bs=614400 count=1 > /dev/fb0
```

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **`Makefile: missing separator` during `make menuconfig`** | Browser copy-paste converted Makefile recipe tabs to spaces | Run `sed -i 's/^    /\t/'` on both `Makefile`s as shown in Steps 3 & 4 |
| **`kmod-vfb-simple` missing from `make menuconfig`** | `CONFIG_DISPLAY_SUPPORT` is disabled or `tmp/.packageinfo` is stale | Add `CONFIG_DISPLAY_SUPPORT=y` to `.config`, run `rm -rf tmp/.packageinfo tmp/info logs/ && make defconfig` |
| **Monitor stays on default color bars** | `IO3` is floating instead of tied to `GND`, or `spi2hdmi-bridge` isn't running | Verify `IO3` → `GND` continuity and run `/etc/init.d/spi2hdmi restart` |
| **Only bottom 1–2 lines update when writing `/dev/fb0`** | Single SPI transfer exceeded MT7981 32 KB DMA limit | Ensure `BAND_LINES` in `spi2hdmi_bridge.c` is `<= 16` (`20,480` bytes per transfer) |
| **Image appears confined to top-left quarter** | SPI2HDMI is stuck in `2×` zoom (`0x88 0x02`) from an earlier test | Unplug and replug the SPI2HDMI 5V wire to reset FPGA registers, then restart `spi2hdmi` |
| **`/dev/spidev2.0` not found** | Device tree overlay not applied or `kmod-spi-dev` not loaded | Check `ls /dev/spidev*` (update `/etc/init.d/spi2hdmi` if enumerated as `/dev/spidev1.0`) and run `modprobe spidev` |
| **`GPIO_GET_LINEHANDLE_IOCTL` fails (`Device or resource busy`)** | `GPIO 10` is claimed by another DT node (`dc-gpios` or `interrupts`) | Remove any `dc-gpios` / `GPIO 10` reference from your `.dtso` so `/dev/gpiochip0` owns line `10` |
| **`package/install` fails with vermagic mismatch** | Stale `.ipk` files in `bin/` from an earlier kernel config | Run `rm -rf bin/ && make target/linux/install V=s && make package/index V=s && make -j$(nproc)` |
| **Red and Blue colors appear swapped** | Endianness mismatch between RGB565 host memory and SPI2HDMI | Keep `__builtin_bswap16()` enabled in `spi2hdmi_bridge.c` |


# DISPLAYMODULE — OpenWrt One SPI2HDMI Display Bridge (`640×480` RGB565)

Run a **Sipeed SPI2HDMI** (Gowin FPGA MIPI-DBI to HDMI bridge) on the **OpenWrt One** (`MediaTek MT7981B` / Filogic 820) via its mikroBUS header at **640×480 @ 16-bit RGB565**.

## Architecture Overview

1. **`vfb-simple.ko` (Kernel Module):** Creates a self-contained `/dev/fb0` (`640×480` 16-bit RGB565) virtual framebuffer in system RAM.
2. **`spi2hdmi-bridge` (Userspace Daemon):** Memory-maps `/dev/fb0`, detects dirty 16-scanline bands (`20,480` bytes each, staying under the MT7981 32 KB DMA limit), byte-swaps little-endian RGB565 to big-endian SPI format, and transmits each band with explicit `0x2A`/`0x2B` windows over `/dev/spidev2.0` (`spidev.bufsiz=32768`) while driving Data/Command (`D/C`) via `/dev/gpiochip0`.

## Hardware Wiring (OpenWrt One mikroBUS → Sipeed SPI2HDMI)

| Sipeed SPI2HDMI Pin | OpenWrt One mikroBUS Pin | MT7981B Function | Notes |
| :--- | :--- | :--- | :--- |
| **5V** | **5V** | 5V Power | Powers the SPI2HDMI FPGA board |
| **GND** | **GND** | Ground | Common ground reference |
| **SCK** | **SCK** | `SPI1_CLK` | SPI Clock (`30 MHz` active transfer speed) |
| **IO0** | **MOSI** | `SPI1_MOSI` | SPI Data Out (Master Out, Slave In) |
| **CS** | **CS** | `SPI1_CS` | SPI Chip Select (Active Low) |
| **IO1** | **INT** | `GPIO 10` | Data/Command (`0` = Command, `1` = Data) |
| **IO3** | **GND** | Ground | **Must be tied to GND** to select 4-wire SPI mode |
| **RST** | **RST** *(Optional)* | `GPIO 2` | Connected to mikroBUS RST (left high-Z/unused in initial build) |

## Step 1: Clone OpenWrt & Install Feeds

```bash
git clone https://github.com/openwrt/openwrt.git
cd openwrt
git checkout v25.12.7

./scripts/feeds update -a
./scripts/feeds install -a
```

## Step 2: Add the Device Tree Overlay (`.dtso`) & Register in `filogic.mk`

1. Create `target/linux/mediatek/dts/mt7981b-openwrt-one-mikrobus-spidev.dtso`:

```bash
mkdir -p target/linux/mediatek/dts

cat << 'EOF' > target/linux/mediatek/dts/mt7981b-openwrt-one-mikrobus-spidev.dtso
// SPDX-License-Identifier: GPL-2.0-or-later OR MIT
/*
 * Copyright (C) 2026
 * Author: Mark Birss <mark.birss@gmail.com>
 */

/dts-v1/;
/plugin/;

/ {
        compatible = "openwrt,one", "mediatek,mt7981";

        fragment@0 {
                target = <&spi1>;
                __overlay__ {
                        status = "okay";

                        spidev@0 {
                                compatible = "silabs,si3210";
                                reg = <0>;
                                #address-cells = <1>;
                                #size-cells = <0>;
                                spi-max-frequency = <52000000>;
                        };
                };
        };
};
EOF
```

2. Register `mt7981b-openwrt-one-mikrobus-spidev` under `define Device/openwrt_one` in `target/linux/mediatek/image/filogic.mk` so it is packaged into the FIT image:

```makefile
DEVICE_DTS_OVERLAY := \
    mt7981b-openwrt-one-mikrobus-spidev
```

## Step 3: Create the `vfb-simple` Virtual Framebuffer Kernel Package

```bash
mkdir -p package/kernel/vfb-simple/src

cat << 'EOF' > package/kernel/vfb-simple/Makefile
include \$(TOPDIR)/rules.mk
include \$(INCLUDE_DIR)/kernel.mk

PKG_NAME:=vfb-simple
PKG_RELEASE:=1

include \$(INCLUDE_DIR)/package.mk

define KernelPackage/vfb-simple
  SUBMENU:=Video Support
  TITLE:=Simple 640x480 RGB565 Virtual Framebuffer
  DEPENDS:=+kmod-fb
  FILES:=\$(PKG_BUILD_DIR)/vfb_simple.ko
  AUTOLOAD:=\$(call AutoLoad,80,vfb_simple)
endef

define Build/Prepare
    mkdir -p \$(PKG_BUILD_DIR)
    \$(CP) ./src/* \$(PKG_BUILD_DIR)/
endef

define Build/Compile
    \$(KERNEL_MAKE) M="\$(PKG_BUILD_DIR)" modules
endef

\$(eval \$(call KernelPackage,vfb-simple))
EOF
sed -i 's/^    /\t/' package/kernel/vfb-simple/Makefile

echo "obj-m += vfb_simple.o" > package/kernel/vfb-simple/src/Makefile

cat << 'EOF' > package/kernel/vfb-simple/src/vfb_simple.c
#include <linux/module.h>
#include <linux/fb.h>
#include <linux/vmalloc.h>
#include <linux/mm.h>
#include <linux/uaccess.h>

#define VFB_WIDTH  640
#define VFB_HEIGHT 480
#define VFB_BPP    16
#define VFB_SIZE   PAGE_ALIGN(VFB_WIDTH * VFB_HEIGHT * (VFB_BPP / 8))

static struct fb_info *info;
static void *vmem;
static u32 pseudo_palette[16];

static struct fb_var_screeninfo vfb_var = {
	.xres = VFB_WIDTH,
	.yres = VFB_HEIGHT,
	.xres_virtual = VFB_WIDTH,
	.yres_virtual = VFB_HEIGHT,
	.bits_per_pixel = VFB_BPP,
	.red   = { .offset = 11, .length = 5 },
	.green = { .offset = 5,  .length = 6 },
	.blue  = { .offset = 0,  .length = 5 },
	.activate = FB_ACTIVATE_NOW,
};

static struct fb_fix_screeninfo vfb_fix = {
	.id = "displaymodule_fb",
	.type = FB_TYPE_PACKED_PIXELS,
	.visual = FB_VISUAL_TRUECOLOR,
	.line_length = VFB_WIDTH * (VFB_BPP / 8),
	.smem_len = VFB_SIZE,
	.accel = FB_ACCEL_NONE,
};

static ssize_t vfb_read(struct fb_info *fb, char __user *buf,
			size_t count, loff_t *ppos)
{
	unsigned long p = *ppos;
	if (p >= VFB_SIZE)
		return 0;
	if (count > VFB_SIZE - p)
		count = VFB_SIZE - p;
	if (copy_to_user(buf, (char *)vmem + p, count))
		return -EFAULT;
	*ppos += count;
	return count;
}

static ssize_t vfb_write(struct fb_info *fb, const char __user *buf,
			 size_t count, loff_t *ppos)
{
	unsigned long p = *ppos;
	if (p >= VFB_SIZE)
		return -ENOSPC;
	if (count > VFB_SIZE - p)
		count = VFB_SIZE - p;
	if (copy_from_user((char *)vmem + p, buf, count))
		return -EFAULT;
	*ppos += count;
	return count;
}

static int vfb_setcolreg(unsigned regno, unsigned red, unsigned green,
			 unsigned blue, unsigned transp, struct fb_info *fb)
{
	if (regno >= 16)
		return -EINVAL;
	((u32 *)fb->pseudo_palette)[regno] =
		((red >> 11) << 11) | ((green >> 10) << 5) | (blue >> 11);
	return 0;
}

static int vfb_mmap(struct fb_info *fb, struct vm_area_struct *vma)
{
	return remap_vmalloc_range(vma, (void *)fb->screen_base, vma->vm_pgoff);
}

static const struct fb_ops vfb_ops = {
	.owner        = THIS_MODULE,
	.fb_read      = vfb_read,
	.fb_write     = vfb_write,
	.fb_setcolreg = vfb_setcolreg,
	.fb_mmap      = vfb_mmap,
};

static int __init vfb_init(void)
{
	vmem = vmalloc_user(VFB_SIZE);
	if (!vmem)
		return -ENOMEM;

	info = framebuffer_alloc(0, NULL);
	if (!info) {
		vfree(vmem);
		return -ENOMEM;
	}

	info->screen_base = (char __iomem *)vmem;
	info->screen_size = VFB_SIZE;
	info->fbops = &vfb_ops;
	info->var = vfb_var;
	info->fix = vfb_fix;
	info->pseudo_palette = pseudo_palette;

	if (register_framebuffer(info) < 0) {
		framebuffer_release(info);
		vfree(vmem);
		return -EINVAL;
	}

	pr_info("DISPLAYMODULE: registered /dev/fb%d (%dx%d RGB565)\n",
		info->node, VFB_WIDTH, VFB_HEIGHT);
	return 0;
}

static void __exit vfb_exit(void)
{
	unregister_framebuffer(info);
	framebuffer_release(info);
	vfree(vmem);
}

module_init(vfb_init);
module_exit(vfb_exit);
MODULE_LICENSE("GPL");
EOF
```

## Step 4: Create the `spi2hdmi-bridge` Userspace Package & Service

*(The init script ensures `spidev` is loaded with `bufsiz=32768` so `20,480`-byte 16-scanline transfers succeed without `-EMSGSIZE`).*

```bash
mkdir -p package/utils/spi2hdmi-bridge/src package/utils/spi2hdmi-bridge/files

cat << 'EOF' > package/utils/spi2hdmi-bridge/Makefile
include \$(TOPDIR)/rules.mk

PKG_NAME:=spi2hdmi-bridge
PKG_RELEASE:=1

include \$(INCLUDE_DIR)/package.mk

define Package/spi2hdmi-bridge
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Windowed SPI2HDMI Framebuffer Bridge
  DEPENDS:=+kmod-spi-dev +kmod-vfb-simple
endef

define Build/Prepare
    mkdir -p \$(PKG_BUILD_DIR)
    \$(CP) ./src/* \$(PKG_BUILD_DIR)/
endef

define Build/Compile
    \$(TARGET_CC) \$(TARGET_CFLAGS) -O2 \$(PKG_BUILD_DIR)/spi2hdmi_bridge.c -o \$(PKG_BUILD_DIR)/spi2hdmi-bridge
endef

define Package/spi2hdmi-bridge/install
    \$(INSTALL_DIR) \$(1)/usr/sbin
    \$(INSTALL_BIN) \$(PKG_BUILD_DIR)/spi2hdmi-bridge \$(1)/usr/sbin/
    \$(INSTALL_DIR) \$(1)/etc/init.d
    \$(INSTALL_BIN) ./files/spi2hdmi.init \$(1)/etc/init.d/spi2hdmi
endef

\$(eval \$(call BuildPackage,spi2hdmi-bridge))
EOF
sed -i 's/^    /\t/' package/utils/spi2hdmi-bridge/Makefile

cat << 'EOF' > package/utils/spi2hdmi-bridge/src/spi2hdmi_bridge.c
#include <fcntl.h>
#include <linux/gpio.h>
#include <linux/spi/spidev.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

#define W 640
#define H 480
#define BAND_LINES 16 /* 16 * 1280 = 20,480 bytes (< 32KB MT7981 DMA & spidev bufsiz) */
#define DC_GPIO_LINE 10
#define SPI_SPEED 30000000

static int spi_fd, dc_line_fd;

static void dc_set(uint8_t val)
{
	struct gpiohandle_data data = { .values = { val } };
	ioctl(dc_line_fd, GPIOHANDLE_SET_LINE_VALUES_IOCTL, &data);
}

static void spi_write_buf(const uint8_t *buf, size_t len)
{
	struct spi_ioc_transfer tr = {
		.tx_buf = (unsigned long)buf,
		.len = len,
		.speed_hz = SPI_SPEED,
		.bits_per_word = 8,
	};
	ioctl(spi_fd, SPI_IOC_MESSAGE(1), &tr);
}

static void send_cmd(uint8_t cmd, const uint8_t *data, size_t len)
{
	dc_set(0);
	spi_write_buf(&cmd, 1);
	if (len > 0) {
		dc_set(1);
		spi_write_buf(data, len);
	}
}

int main(int argc, char **argv)
{
	const char *spi_dev = (argc > 1) ? argv[1] : "/dev/spidev2.0";
	const char *fb_dev  = (argc > 2) ? argv[2] : "/dev/fb0";

	int chip_fd = open("/dev/gpiochip0", O_RDWR);
	if (chip_fd < 0) {
		perror("open /dev/gpiochip0");
		return 1;
	}

	struct gpiohandle_request req;
	memset(&req, 0, sizeof(req));
	req.lineoffsets[0] = DC_GPIO_LINE;
	req.flags = GPIOHANDLE_REQUEST_OUTPUT;
	req.lines = 1;
	strcpy(req.consumer_label, "spi2hdmi-dc");

	if (ioctl(chip_fd, GPIO_GET_LINEHANDLE_IOCTL, &req) < 0) {
		perror("GPIO_GET_LINEHANDLE_IOCTL");
		return 1;
	}
	dc_line_fd = req.fd;
	close(chip_fd);

	spi_fd = open(spi_dev, O_RDWR);
	if (spi_fd < 0) {
		perror("open spidev");
		return 1;
	}

	uint8_t mode = 0, bits = 8;
	uint32_t speed = SPI_SPEED;
	ioctl(spi_fd, SPI_IOC_WR_MODE, &mode);
	ioctl(spi_fd, SPI_IOC_WR_BITS_PER_WORD, &bits);
	ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

	/* Init Sipeed SPI2HDMI: 1x zoom (640x480), RGB565, Display ON */
	uint8_t zoom = 0x01, fmt = 0x55;
	send_cmd(0x88, &zoom, 1);
	send_cmd(0x3A, &fmt, 1);
	send_cmd(0x29, NULL, 0);

	int fb_fd = open(fb_dev, O_RDONLY);
	if (fb_fd < 0) {
		perror("open framebuffer");
		return 1;
	}

	size_t fb_bytes = W * H * 2;
	uint8_t *fb = mmap(NULL, fb_bytes, PROT_READ, MAP_SHARED, fb_fd, 0);
	uint8_t *shadow = calloc(1, fb_bytes);
	uint8_t *band_buf = malloc(BAND_LINES * W * 2);

	/* Force initial full-screen draw */
	memset(shadow, 0xFF, fb_bytes);

	while (1) {
		for (int y = 0; y < H; y += BAND_LINES) {
			size_t offset = y * W * 2;
			size_t chunk  = BAND_LINES * W * 2;

			if (memcmp(fb + offset, shadow + offset, chunk) == 0)
				continue;

			memcpy(shadow + offset, fb + offset, chunk);

			/* Byte-swap RGB565 little-endian -> big-endian for SPI2HDMI */
			const uint16_t *src = (const uint16_t *)(shadow + offset);
			uint16_t *dst = (uint16_t *)band_buf;
			for (size_t i = 0; i < (chunk / 2); i++)
				dst[i] = __builtin_bswap16(src[i]);

			uint8_t caset[4] = { 0, 0, (W - 1) >> 8, (W - 1) & 0xFF };
			uint8_t raset[4] = { y >> 8, y & 0xFF, (y + BAND_LINES - 1) >> 8, (y + BAND_LINES - 1) & 0xFF };
			uint8_t ramwr = 0x2C;

			send_cmd(0x2A, caset, 4);
			send_cmd(0x2B, raset, 4);
			dc_set(0);
			spi_write_buf(&ramwr, 1);
			dc_set(1);
			spi_write_buf(band_buf, chunk);
		}
		usleep(20000); /* 50 Hz poll */
	}
	return 0;
}
EOF


cat << 'EOF' > package/utils/spi2hdmi-bridge/files/spi2hdmi.init
#!/bin/sh /etc/rc.common

START=95
USE_PROCD=1

start_service() {
	if [ ! -d /sys/module/spidev ] || [ "\$(cat /sys/module/spidev/parameters/bufsiz 2>/dev/null)" -lt 32768 ]; then
		rmmod spidev 2>/dev/null
		modprobe spidev bufsiz=32768
	fi

	procd_open_instance
	procd_set_param command /usr/sbin/spi2hdmi-bridge /dev/spidev2.0 /dev/fb0
	procd_set_param respawn
	procd_close_instance
}
EOF
chmod +x package/utils/spi2hdmi-bridge/files/spi2hdmi.init
```

## Step 5: Enable Display Support, Configure Target & Build Image

1. Run `make menuconfig` and set the target profile:
   * **Target System:** `MediaTek ARM`
   * **Subtarget:** `Filogic 8x0 (MT798x)`
   * **Target Profile:** `OpenWrt One`
   * **Global build settings:** `[*] Enable display support` (`CONFIG_DISPLAY_SUPPORT=y`)
2. Enable `CONFIG_DISPLAY_SUPPORT=y`, set `spidev bufsiz=32768` in `files/etc/modules.d/spi-dev`, and refresh OpenWrt's package cache:

```bash
mkdir -p files/etc/modules.d
echo "spidev bufsiz=32768" > files/etc/modules.d/spi-dev

cat << 'EOF' >> .config
CONFIG_DISPLAY_SUPPORT=y
CONFIG_PACKAGE_kmod-spi-dev=y
CONFIG_PACKAGE_kmod-fb=y
CONFIG_PACKAGE_kmod-vfb-simple=y
CONFIG_PACKAGE_spi2hdmi-bridge=y
EOF

rm -rf tmp/.packageinfo tmp/info logs/
make defconfig
```

3. Download sources and build the image:

```bash
make download -j$(nproc)
make -j$(nproc) V=s
```

## Step 6: Deploy, Enable Device Tree Overlay & Test on OpenWrt One

1. Flash the compiled `sysupgrade` image from `bin/targets/mediatek/filogic/` (or copy updated binaries via `scp`):

```bash
scp build_dir/target-aarch64-openwrt-linux-musl_musl/spi2hdmi-bridge/spi2hdmi-bridge root@192.168.1.1:/usr/sbin/spi2hdmi-bridge
scp build_dir/target-aarch64-openwrt-linux-musl_musl/linux-mediatek_filogic/vfb-simple/vfb_simple.ko root@192.168.1.1:/lib/modules/\$(uname -r)/
```

2. Once booted, enable the `mt7981b-openwrt-one-mikrobus-spidev` device tree overlay in U-Boot via `fw_setenv` and reboot:

```sh
fw_setenv boot_production 'led white on ; run ubi_read_production && bootm \(loadaddr#\)bootconf#mt7981b-openwrt-one-mikrobus-spidev ; led white off'
reboot
```

3. Power-cycle the SPI2HDMI 5V line once after rebooting, then verify devices, `spidev` buffer size (`32768`), and framebuffer fills:

```sh
ls -l /dev/spidev2.0 /dev/fb0
cat /sys/module/spidev/parameters/bufsiz
cat /sys/class/graphics/fb0/virtual_size
ps | grep spi2hdmi-bridge

# Full-screen solid white (614,400 bytes)
dd if=/dev/zero bs=614400 count=1 | tr '\000' '\377' > /dev/fb0

# Clear back to solid black
dd if=/dev/zero bs=614400 count=1 > /dev/fb0
```

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **`/dev/spidev2.0` missing after boot** | FIT device tree overlay not enabled in U-Boot `boot_production` | Run `fw_setenv boot_production 'led white on ; run ubi_read_production && bootm $loadaddr#$bootconf#mt7981b-openwrt-one-mikrobus-spidev ; led white off'` and `reboot` |
| **`SPI_IOC_MESSAGE` fails or screen stays blank** | `spidev` default buffer size (`4096`) is smaller than `20,480`-byte band | Check `cat /sys/module/spidev/parameters/bufsiz` (must be `32768`); reload with `modprobe spidev bufsiz=32768` |
| **`Makefile: missing separator` during `make menuconfig`** | Browser copy-paste converted Makefile recipe tabs to spaces | Run `sed -i 's/^    /\t/'` on both `Makefile`s as shown in Steps 3 & 4 |
| **`kmod-vfb-simple` missing from `make menuconfig`** | `CONFIG_DISPLAY_SUPPORT` is disabled or `tmp/.packageinfo` is stale | Add `CONFIG_DISPLAY_SUPPORT=y` to `.config`, run `rm -rf tmp/.packageinfo tmp/info logs/ && make defconfig` |
| **Monitor stays on default color bars** | `IO3` is floating instead of tied to `GND`, or `spi2hdmi-bridge` isn't running | Verify `IO3` → `GND` continuity and run `/etc/init.d/spi2hdmi restart` |
| **Image appears confined to top-left quarter** | SPI2HDMI is stuck in `2×` zoom (`0x88 0x02`) from an earlier test | Unplug and replug the SPI2HDMI 5V wire to reset FPGA registers, then restart `spi2hdmi` |
| **`GPIO_GET_LINEHANDLE_IOCTL` fails (`Device or resource busy`)** | `GPIO 10` is claimed by another DT node (`dc-gpios` or `interrupts`) | Remove any `dc-gpios` / `GPIO 10` reference from your `.dtso` so `/dev/gpiochip0` owns line `10` |
| **`package/install` fails with vermagic mismatch** | Stale `.ipk` files in `bin/` from an earlier kernel config | Run `rm -rf bin/ && make target/linux/install V=s && make package/index V=s && make -j$(nproc)` |
| **Red and Blue colors appear swapped** | Endianness mismatch between RGB565 host memory and SPI2HDMI | Keep `__builtin_bswap16()` enabled in `spi2hdmi_bridge.c` |
