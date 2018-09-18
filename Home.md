Welcome to the UUU (Universal Update Utility). This is an evolution of MFGTools (aka MFGTools v3).

With the time, the need for an update utility portable to Linux and Windows increased. UUU have the same usage on both Windows and Linux. It means the same script works on both OS.

# Usage

        uuu (Universal Update Utility) for nxp imx chips -- lib1.1.61-7-g5b4b715

        uuu [-d -m -v -V] <bootloader|cmdlists|cmd>

            bootloader  download bootloader to board by usb
            cmdlist     run all commands in cmdlist file
                        If it is path, search uuu.auto in dir
                        If it is zip, search uuu.auto in zip
            cmd         Run one command, use -H see detail
                        example: SDPS: boot -f flash.bin
            -d          Deamon mode, wait for forever.
            -v -V       verbose mode, -V enable libusb error\warning info
            -m          USBPATH Only monitor these pathes.
                            -m 1:2 -m 1:3

        uuu -s          Enter shell mode. uuu.inputlog record all input commands
                        you can use "uuu uuu.inputlog" next time to run all commands

        uuu -h -H       show help, -H means detail helps

        uuu [-d -m -v] -b[run] <emmc|emmc_all|qspi|sd|sd_all|spl> arg...
                Run Built-in scripts
                emmc    burn boot loader to eMMC boot partition
                        arg0: _flash.bin
                emmc_all        burn whole image to eMMC
                        arg0: _flash.bin
                        arg1: _rootfs.sdcard
                qspi    burn boot loader to qspi nor flash
                        arg0: _flexspi.bin  bootloader
                        arg1: _image[Optional]  image burn to flexspi, default is the same as bootloader
                sd      burn boot loader to sd card
                        arg0: _flash.bin
                sd_all  burn whole image to sd card
                        arg0: _flash.bin
                        arg1: _rootfs.sdcard
                spl     boot spl and uboot
                        arg0: _flash.bin

        uuu -bshow <emmc|emmc_all|qspi|sd|sd_all|spl>
                Show built-in script

# Uboot fastboot environment

Variable | Description
---------|------------
`fastboot_dev`|fastboot flash device, support mmc and sata
`fastboot_buffer`|fastboot download buffer adddress
`fastboot_bytes`|fastboot download file size
`emmc_dev`|eMMC device number
`sd_dev`|sd slot device number

# Example

See some examples on how to use UUU
* [Usage Example](Example)
* [Sample-script](Sample-script)

# L4.9.123_2.3.0_8MM GA

It is first official BSP release to support uuu
For L4.9.123_2.3.0_8MM GA with i.MX8M Mini, see [[How-to-use-UUU-on-Windows]]