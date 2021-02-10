# Boot repair tips and tricks

When you install Linux in some special configurations (most particularly multi-OS systems), you may encounter problems with booting up into any of the installed OSs. This is most usually caused by wrong GRUB installation/configuration. This problem seems to be very frequent in NVME SSD-based configuration.

Fortunately, there are many workarounds for this problem.

## Using Boot repair image
A very convenient tool is an bootable image-based tool, Boot repair disk (https://sourceforge.net/projects/boot-repair-cd/files/). This tool detects common configuration problems with GRUB and attempts to resolve them.

The instructions are the following
1. Download the image, flash to a bootable device (presumably an USB-key) with the tool of choice (e.g., Rufus, UUI)
2. Boot this image on start
3. Follow the detailed instructions (most actions are automatic)