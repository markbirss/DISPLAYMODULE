# DISPLAYMODULE — OpenWrt One SPI2HDMI Display Bridge (`640×480` RGB565)
DIY HDMI output for OpenWRT One on mikroBUS socket using spi2hdmi module

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/98e07ca0-d636-42b4-9f16-ace2897fed10" />

<img width="1600" height="1311" alt="image" src="https://github.com/user-attachments/assets/6a3d259f-85cd-4567-91c4-05df20e2d566" />

<img width="840" height="917" alt="image" src="https://github.com/user-attachments/assets/7d293350-5817-4af0-86a2-57d851ed451c" />

<img width="1080" height="500" alt="image" src="https://github.com/user-attachments/assets/39599360-af29-4cc5-b8c6-40fc9b6f8ff3" />

<img width="1457" height="1967" alt="image" src="https://github.com/user-attachments/assets/9554ab48-e893-4239-ab35-5bab53e5d6df" />

<img width="1301" height="757" alt="image" src="https://github.com/user-attachments/assets/364ae7fd-05ed-4f2a-a400-4b8534c0f01f" />

<img width="1334" height="778" alt="image" src="https://github.com/user-attachments/assets/b1d3e4fa-d349-4aa8-b08a-8319e101f930" />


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

<img width="988" height="645" alt="image" src="https://github.com/user-attachments/assets/57e732c4-97ba-44cb-85dc-e01d592a630b" />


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
    (CP) ./src/* (PKG_BUILD_DIR)/
endef

define Build/Compile
    \((KERNEL_MAKE) M="\)(PKG_BUILD_DIR)" modules
endef

(eval (call KernelPackage,vfb-simple))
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
#define VFB_STRIDE (VFB_WIDTH * 2)
#define VFB_SIZE   PAGE_ALIGN(VFB_WIDTH * VFB_HEIGHT * 2)

static struct fb_info *info;
static void *vmem;
static u32 pseudo_palette[16];

static void vfb_fillrect(struct fb_info *p, const struct fb_fillrect *rect)
{
	u32 fg;
	u16 *dst;
	int y, x;

	if (rect->rop != ROP_COPY)
		return;

	fg = (p->fix.visual == FB_VISUAL_TRUECOLOR) ?
		((u32 *)p->pseudo_palette)[rect->color] : rect->color;

	for (y = rect->dy; y < rect->dy + rect->height && y < VFB_HEIGHT; y++) {
		dst = (u16 *)((u8 *)vmem + y * VFB_STRIDE) + rect->dx;
		for (x = 0; x < rect->width && (rect->dx + x) < VFB_WIDTH; x++)
			dst[x] = (u16)fg;
	}
}

static void vfb_copyarea(struct fb_info *p, const struct fb_copyarea *area)
{
	int y;
	size_t bytes = area->width * 2;

	if (area->dy <= area->sy) {
		for (y = 0; y < area->height; y++) {
			memmove((u8 *)vmem + (area->dy + y) * VFB_STRIDE + area->dx * 2,
				(u8 *)vmem + (area->sy + y) * VFB_STRIDE + area->sx * 2,
				bytes);
		}
	} else {
		for (y = area->height - 1; y >= 0; y--) {
			memmove((u8 *)vmem + (area->dy + y) * VFB_STRIDE + area->dx * 2,
				(u8 *)vmem + (area->sy + y) * VFB_STRIDE + area->sx * 2,
				bytes);
		}
	}
}

static void vfb_imageblit(struct fb_info *p, const struct fb_image *image)
{
	u32 fg, bg;
	const u8 *src = image->data;
	int y, x, pitch;

	if (image->depth != 1)
		return;

	fg = (p->fix.visual == FB_VISUAL_TRUECOLOR) ?
		((u32 *)p->pseudo_palette)[image->fg_color] : image->fg_color;
	bg = (p->fix.visual == FB_VISUAL_TRUECOLOR) ?
		((u32 *)p->pseudo_palette)[image->bg_color] : image->bg_color;

	pitch = (image->width + 7) / 8;
	for (y = 0; y < image->height && (image->dy + y) < VFB_HEIGHT; y++) {
		u16 *dst = (u16 *)((u8 *)vmem + (image->dy + y) * VFB_STRIDE) + image->dx;
		const u8 *row = src + y * pitch;
		for (x = 0; x < image->width && (image->dx + x) < VFB_WIDTH; x++) {
			u8 bit = (row[x >> 3] >> (7 - (x & 7))) & 1;
			dst[x] = bit ? (u16)fg : (u16)bg;
		}
	}
}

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
	.id = "displaystick_fb",
	.type = FB_TYPE_PACKED_PIXELS,
	.visual = FB_VISUAL_TRUECOLOR,
	.line_length = VFB_STRIDE,
	.smem_len = VFB_SIZE,
	.accel = FB_ACCEL_NONE,
};

static const struct fb_ops vfb_ops = {
	.owner        = THIS_MODULE,
	.fb_read      = vfb_read,
	.fb_write     = vfb_write,
	.fb_setcolreg = vfb_setcolreg,
	.fb_fillrect  = vfb_fillrect,
	.fb_copyarea  = vfb_copyarea,
	.fb_imageblit = vfb_imageblit,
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

	pr_info("SPI2HDMI: registered /dev/fb%d (%dx%d RGB565)\n",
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
    (CP) ./src/* (PKG_BUILD_DIR)/
endef

define Build/Compile
    \((TARGET_CC)\)(TARGET_CFLAGS) -O2 \((PKG_BUILD_DIR)/spi2hdmi_bridge.c -o\)(PKG_BUILD_DIR)/spi2hdmi-bridge
endef

define Package/spi2hdmi-bridge/install
    \$(INSTALL_DIR) \$(1)/usr/sbin
    \((INSTALL_BIN)\)(PKG_BUILD_DIR)/spi2hdmi-bridge \$(1)/usr/sbin/
    \$(INSTALL_DIR) \$(1)/etc/init.d
    \$(INSTALL_BIN) ./files/spi2hdmi.init \$(1)/etc/init.d/spi2hdmi
endef

(eval (call BuildPackage,spi2hdmi-bridge))
EOF
sed -i 's/^    /\t/' package/utils/spi2hdmi-bridge/Makefile

cat << 'EOF' > package/utils/spi2hdmi-bridge/src/spi2hdmi_bridge.c
#define _GNU_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <linux/fb.h>
#include <linux/gpio.h>
#include <linux/spi/spidev.h>
#include <signal.h>
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <time.h>
#include <unistd.h>

#define SPI_DEV         "/dev/spidev2.0"
#define SPI_SPEED_HZ    30000000U
#define SPI_CHUNK_SIZE  4096U

#define GPIO_CHIP       "/dev/gpiochip0"
#define DC_OFFSET       10  /* mikroBUS INT = GPIO 10 */

#define WIDTH           640
#define HEIGHT          480
#define TARGET_FPS      30

static volatile sig_atomic_t running = 1;

static void handle_sig(int sig) {
    (void)sig;
    running = 0;
}

static void msleep(unsigned int ms) {
    struct timespec ts = {
        .tv_sec = ms / 1000,
        .tv_nsec = (ms % 1000) * 1000000L
    };
    nanosleep(&ts, NULL);
}

static int gpio_set(int line_fd, int val) {
    struct gpio_v2_line_values vals = {
        .bits = val ? 1 : 0,
        .mask = 1
    };
    return ioctl(line_fd, GPIO_V2_LINE_SET_VALUES_IOCTL, &vals);
}

static int spi_write_bytes(int spi_fd, const uint8_t *buf, size_t len) {
    size_t offset = 0;
    while (offset < len) {
        size_t chunk = len - offset;
        if (chunk > SPI_CHUNK_SIZE) chunk = SPI_CHUNK_SIZE;

        struct spi_ioc_transfer tr = {
            .tx_buf = (uintptr_t)(buf + offset),
            .rx_buf = 0,
            .len = (uint32_t)chunk,
            .speed_hz = SPI_SPEED_HZ,
            .bits_per_word = 8,
        };
        if (ioctl(spi_fd, SPI_IOC_MESSAGE(1), &tr) < 0) {
            perror("SPI_IOC_MESSAGE");
            return -1;
        }
        offset += chunk;
    }
    return 0;
}

static int send_cmd(int spi_fd, int dc_fd, uint8_t cmd) {
    gpio_set(dc_fd, 0);
    return spi_write_bytes(spi_fd, &cmd, 1);
}

static int send_data(int spi_fd, int dc_fd, const uint8_t *data, size_t len) {
    gpio_set(dc_fd, 1);
    return spi_write_bytes(spi_fd, data, len);
}

static int spi2hdmi_init(int spi_fd, int dc_fd) {
    if (send_cmd(spi_fd, dc_fd, 0x01) < 0) return -1;
    msleep(120);
    if (send_cmd(spi_fd, dc_fd, 0x11) < 0) return -1;
    msleep(120);

    uint8_t pixfmt = 0x55;
    if (send_cmd(spi_fd, dc_fd, 0x3A) < 0) return -1;
    if (send_data(spi_fd, dc_fd, &pixfmt, 1) < 0) return -1;

    uint8_t madctl = 0x00;
    if (send_cmd(spi_fd, dc_fd, 0x36) < 0) return -1;
    if (send_data(spi_fd, dc_fd, &madctl, 1) < 0) return -1;

    if (send_cmd(spi_fd, dc_fd, 0x29) < 0) return -1;
    msleep(20);

    return 0;
}

static int push_rect_rgb565(int spi_fd, int dc_fd,
                            const uint16_t *fb, uint16_t x0, uint16_t y0,
                            uint16_t x1, uint16_t y1, uint8_t *tx_buf) {
    uint8_t caset[4] = {
        (uint8_t)(x0 >> 8), (uint8_t)(x0 & 0xFF),
        (uint8_t)(x1 >> 8), (uint8_t)(x1 & 0xFF)
    };
    uint8_t raset[4] = {
        (uint8_t)(y0 >> 8), (uint8_t)(y0 & 0xFF),
        (uint8_t)(y1 >> 8), (uint8_t)(y1 & 0xFF)
    };

    if (send_cmd(spi_fd, dc_fd, 0x2A) < 0) return -1;
    if (send_data(spi_fd, dc_fd, caset, 4) < 0) return -1;

    if (send_cmd(spi_fd, dc_fd, 0x2B) < 0) return -1;
    if (send_data(spi_fd, dc_fd, raset, 4) < 0) return -1;

    if (send_cmd(spi_fd, dc_fd, 0x2C) < 0) return -1;

    size_t idx = 0;
    for (uint16_t y = y0; y <= y1; y++) {
        const uint16_t *row = fb + (size_t)y * WIDTH;
        for (uint16_t x = x0; x <= x1; x++) {
            uint16_t px = row[x];
            tx_buf[idx++] = (uint8_t)(px >> 8);
            tx_buf[idx++] = (uint8_t)(px & 0xFF);
        }
    }

    return send_data(spi_fd, dc_fd, tx_buf, idx);
}

int main(int argc, char **argv) {
    const char *spi_path = (argc > 1) ? argv[1] : SPI_DEV;
    const char *fb_path = (argc > 2) ? argv[2] : "/dev/fb0";
    const char *chip_path = (argc > 3) ? argv[3] : GPIO_CHIP;

    signal(SIGINT, handle_sig);
    signal(SIGTERM, handle_sig);

    int fb_fd = open(fb_path, O_RDWR);
    if (fb_fd < 0) {
        perror("open framebuffer");
        return 1;
    }

    struct fb_var_screeninfo vinfo;
    struct fb_fix_screeninfo finfo;
    if (ioctl(fb_fd, FBIOGET_VSCREENINFO, &vinfo) < 0 ||
        ioctl(fb_fd, FBIOGET_FSCREENINFO, &finfo) < 0) {
        perror("FBIOGET_*SCREENINFO");
        close(fb_fd);
        return 1;
    }

    if (vinfo.xres != WIDTH || vinfo.yres != HEIGHT || vinfo.bits_per_pixel != 16) {
        fprintf(stderr, "Error: %s is %ux%u %ubpp (expected %dx%d 16bpp)\n",
                fb_path, vinfo.xres, vinfo.yres, vinfo.bits_per_pixel, WIDTH, HEIGHT);
        close(fb_fd);
        return 1;
    }

    size_t fb_bytes = (size_t)WIDTH * HEIGHT * 2;
    uint16_t *fb_mem = mmap(NULL, finfo.smem_len, PROT_READ | PROT_WRITE, MAP_SHARED, fb_fd, 0);
    if (fb_mem == MAP_FAILED) {
        perror("mmap framebuffer");
        close(fb_fd);
        return 1;
    }

    int spi_fd = open(spi_path, O_RDWR);
    if (spi_fd < 0) {
        perror("open spidev");
        munmap(fb_mem, finfo.smem_len);
        close(fb_fd);
        return 1;
    }

    uint8_t mode = SPI_MODE_3;
    uint8_t bits = 8;
    uint32_t speed = SPI_SPEED_HZ;
    ioctl(spi_fd, SPI_IOC_WR_MODE, &mode);
    ioctl(spi_fd, SPI_IOC_WR_BITS_PER_WORD, &bits);
    ioctl(spi_fd, SPI_IOC_WR_MAX_SPEED_HZ, &speed);

    int chip_fd = open(chip_path, O_RDWR);
    if (chip_fd < 0) {
        perror("open gpiochip");
        close(spi_fd);
        munmap(fb_mem, finfo.smem_len);
        close(fb_fd);
        return 1;
    }

    struct gpio_v2_line_request req;
    memset(&req, 0, sizeof(req));
    req.offsets[0] = DC_OFFSET;
    req.num_lines = 1;
    req.config.flags = GPIO_V2_LINE_FLAG_OUTPUT;
    strcpy(req.consumer, "spi2hdmi_fb0");

    if (ioctl(chip_fd, GPIO_V2_GET_LINE_IOCTL, &req) < 0) {
        perror("GPIO_V2_GET_LINE_IOCTL");
        close(chip_fd);
        close(spi_fd);
        munmap(fb_mem, finfo.smem_len);
        close(fb_fd);
        return 1;
    }
    int dc_fd = req.fd;
    close(chip_fd);

    if (spi2hdmi_init(spi_fd, dc_fd) < 0) {
        fprintf(stderr, "Failed to initialize SPI2HDMI display\n");
        goto cleanup;
    }

    uint16_t *shadow = malloc(fb_bytes);
    uint8_t *tx_buf = malloc(fb_bytes);
    if (!shadow || !tx_buf) {
        perror("malloc");
        free(shadow);
        free(tx_buf);
        goto cleanup;
    }

    memcpy(shadow, fb_mem, fb_bytes);
    push_rect_rgb565(spi_fd, dc_fd, shadow, 0, 0, WIDTH - 1, HEIGHT - 1, tx_buf);

    const unsigned int frame_ms = 1000 / TARGET_FPS;
    while (running) {
        uint16_t min_x = WIDTH, min_y = HEIGHT;
        uint16_t max_x = 0, max_y = 0;
        bool dirty = false;

        for (uint16_t y = 0; y < HEIGHT; y++) {
            const uint16_t *src_row = fb_mem + (size_t)y * WIDTH;
            uint16_t *shd_row = shadow + (size_t)y * WIDTH;

            if (memcmp(src_row, shd_row, WIDTH * 2) != 0) {
                if (!dirty) {
                    min_y = y;
                    dirty = true;
                }
                max_y = y;

                for (uint16_t x = 0; x < WIDTH; x++) {
                    if (src_row[x] != shd_row[x]) {
                        if (x < min_x) min_x = x;
                        if (x > max_x) max_x = x;
                        shd_row[x] = src_row[x];
                    }
                }
            }
        }

        if (dirty) {
            if (push_rect_rgb565(spi_fd, dc_fd, shadow, min_x, min_y, max_x, max_y, tx_buf) < 0) {
                break;
            }
        }

        msleep(frame_ms);
    }

    free(shadow);
    free(tx_buf);

cleanup:
    close(dc_fd);
    close(spi_fd);
    munmap(fb_mem, finfo.smem_len);
    close(fb_fd);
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

```
python3 -c '
open("package/kernel/vfb-simple/Makefile", "w").write("""include $(TOPDIR)/rules.mk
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
\tmkdir -p $(PKG_BUILD_DIR)
\t$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
\t$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" modules
endef

$(eval $(call KernelPackage,vfb-simple))
""")

open("package/utils/spi2hdmi-bridge/Makefile", "w").write("""include $(TOPDIR)/rules.mk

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
\tmkdir -p $(PKG_BUILD_DIR)
\t$(CP) ./src/* $(PKG_BUILD_DIR)/
endef

define Build/Compile
\t$(TARGET_CC) $(TARGET_CFLAGS) -O2 $(PKG_BUILD_DIR)/spi2hdmi_bridge.c -o $(PKG_BUILD_DIR)/spi2hdmi-bridge
endef

define Package/spi2hdmi-bridge/install
\t$(INSTALL_DIR) $(1)/usr/sbin
\t$(INSTALL_BIN) $(PKG_BUILD_DIR)/spi2hdmi-bridge $(1)/usr/sbin/
\t$(INSTALL_DIR) $(1)/etc/init.d
\t$(INSTALL_BIN) ./files/spi2hdmi.init $(1)/etc/init.d/spi2hdmi
endef

$(eval $(call BuildPackage,spi2hdmi-bridge))
""")
'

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
scp build_dir/target-aarch64_cortex-a53_musl/spi2hdmi-bridge/spi2hdmi-bridge root@192.168.1.1:/usr/sbin/spi2hdmi-bridge
scp build_dir/target-aarch64_cortex-a53_musl/linux-mediatek_filogic/vfb-simple/vfb_simple.ko root@192.168.1.1:/lib/modules/\$(uname -r)/
```

2. Once booted, enable the `mt7981b-openwrt-one-mikrobus-spidev` device tree overlay in U-Boot via `fw_setenv` and reboot:

```sh

fw_setenv boot_production 'led white on ; run ubi_read_production && bootm $loadaddr#$bootconf#mt7981b-openwrt-one-mikrobus-spidev ; led white off'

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

# Run HTOP
apk update; apk add htop; TERM=linux htop < /dev/tty1 > /dev/tty1 2>&1 &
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

---

## Requires

https://www.aliexpress.com/item/1005010430090364.html

SPI2HDMI Module

The current batch is sold out. Stock is expected to be restored around January 10 2027.

https://shop.sipeed.com/store/SPI2HDMI

Further Reading
https://wiki.sipeed.com/hardware/en/modules/spi2hdmi/spi2hdmi.html

---

## ⚠️ Disclaimer
> **Warning:** Use of this repository is at your own risk. The project developer accept no liability for hardware damage, malfunctions, or safety hazards resulting from replication.

---

## ☕ Support My Work
If this open hardware project brings utility to you, consider supporting my design pipeline!

[![Buy Me A Coffee](https://img.shields.io/badge/buy_me_a_coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/mark.birss)

