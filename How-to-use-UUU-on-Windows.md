UUU works for both Linux and Windows distributions. This page describes the steps on Windows.

## Download the needed files

To use UUU on windows the following files are required.

* `libusb-1.0.dll`
* `uuu.exe`

The files can be downloaded from the [GitHub's Release tab](https://github.com/NXPmicro/mfgtools/releases)

Besides the USB Lib DLL (`libusb-1.0.dll`) file and the application executable file (`uuu.exe`) the target artifacts (such as boot loaders, kernel, and root filesystem images) should be in the same folder.

The script file `uuu.auto` is optional and is released inside the IMX BSP Release bundle [here](https://www.nxp.com/webapp/Download?colCode=L4.9.123_2.3.0_8MM_GA&appType=license&location=null&Parent_nodeId=1337699481071706174845&Parent_pageType=product) along with all IMX BSP Release artifacts such as the `.sdcard`, `zImage`, boot loaders and DTB files.

:heavy_exclamation_mark: The file `uuu.auto` must be placed in the same folder as the application executable file `uuu.exe`.

### L4.9.123_2.3.0_8MM GA

In the `L4.9.123_2.3.0_8mm-ga` case, the `uuu.auto` flashes all the artifacts to the target eMMC.

The folder content is:

```console
 Directory of C:\Users\people\L4.9.123_2.3.0_8mm-ga

15-Sep-18  09:36 AM    <DIR>          .
15-Sep-18  09:36 AM    <DIR>          ..
13-Sep-18  10:08 AM     2,264,924,160 fsl-image-validation-imx-imx8mmevk.sdcard
12-Sep-18  07:24 PM         1,349,460 imx-boot-imx8mmevk-sd.bin-flash_evk
12-Sep-18  03:56 PM           157,184 libusb-1.0.dll
12-Sep-18  04:17 PM               581 uuu.auto
12-Sep-18  10:07 AM           292,352 uuu.exe
```

:heavy_exclamation_mark: The `uuu.auto` file can be found inside the `L4.9.123_2.3.0_8mm-ga` pre-built bundle [here](https://www.nxp.com/webapp/Download?colCode=L4.9.123_2.3.0_8MM_GA&appType=license&location=null&Parent_nodeId=1337699481071706174845&Parent_pageType=product).

## Install the dependencies

The list of dependencies to use UUU on Windows are listed below.

1. `libusb-1.0.dll`
2. (optional) A serial console emulator (such as [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) or [TeraTerm](https://osdn.net/projects/ttssh2/releases/))
3. (optional) The USB to serial converter driver (see [[How-to-install-USB-to-serial-driver-on-Windows]] for detail)

## Using UUU

UUU application can be executed from the command line (using `CMD`, for example) or automatically with a double click 
from any folder window.

:heavy_exclamation_mark: Open the lower `COM` port to monitor the Cortex A* log messages while UUU is being executed.

### Double click (Not preferred)

When executing from a double click the `uuu.exe` file is executed and looks for the `uuu.auto` script file which should be placed in the same folder as `uuu.exe`. `Uuu.auto` contains the list of commands UUU executes to download, run or flash the images.

See other examples of UUU scripts on [[Sample-script]].

### From command line

Prefer user open some shell, for example `CMD` (which is available on any Windows version) or `PorwerShell` (which can be downloaded and installed)

In this option, when executing only `uuu.exe` from the command line, UUU is executed and reads the file `uuu.auto` in zip file or directory for the script to be executed on the target. 

:heavy_exclamation_mark: The `uuu.auto` file can be found inside the `L4.9.123_2.3.0_8mm-ga` pre-built bundle [here](https://www.nxp.com/webapp/Download?colCode=L4.9.123_2.3.0_8MM_GA&appType=license&location=null&Parent_nodeId=1337699481071706174845&Parent_pageType=product).

1. Setup the board (below steps is example for i.MX8MM Mini EVK boards)
    1. Connect the USB power supply to the `J302` connector (the USB Type-C POWER connector)
    2. Connect the USB Type-C cable from the serial download connector (`J301`) to the host machine
    3. Connect the serial debug (connector `J901`) to the host machine using a USB micro-B cable
    4. Set the boot mode switches to the `Download Mode` (see sticker or silk on the board)
    5. Turn on the board on ON/OFF switch (`SW101`)
2. Open `CMD`
3. Navigate to the folder with the `uuu.exe`, `libusb-1.0.dll`, files and where the images to be installed on the target are located.
4. Execute `uuu.exe` L4.9.123_2.3.0_8mm-ga.zip

UUU starts the flash process by loading the boot loader to the RAM, and using it to make the copy of the binaries. In case everything works fine the final message shows zero errors. See the image below with UUU execution on `CMD` on the left and the Cortex A53 log message on Putty on the right.

[[images/uuu-finish-with-no-error.png]]

:heavy_exclamation_mark: UUU can be used without a `uuu.auto` script. There are some examples on what tasks UUU can perform only from command line on [[Example]]]

## How to update only the bootloader on the SDCard

    uuu.exe -b sd imx-boot-imx8mmevk-sd.bin-flash_evk
