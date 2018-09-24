To talk with uuu, uboot need enable fastboot.

    CONFIG_CMD_FASTBOOT=y
    CONFIG_USB_FUNCTION_FASTBOOT=y
    CONFIG_USB_GADGET=y
    CONFIG_USB_GADGET_DOWNLOAD=y
    CONFIG_USB_GADGET_MANUFACTURER="FSL"
    CONFIG_USB_GADGET_VENDOR_NUM=0x0525
    CONFIG_USB_GADGET_PRODUCT_NUM=0xa4a5
    CONFIG_CI_UDC=y                           # UDC need change according system, some system use CONFIG_USB_DWC3, some use CONFIG_USB_CDNS3
    CONFIG_FSL_FASTBOOT=y
    CONFIG_FASTBOOT=y
    CONFIG_FASTBOOT_BUF_ADDR=0x83800000       # Address need change according system, generally it can be the same as ${LOADADDR}
    CONFIG_FASTBOOT_BUF_SIZE=0x40000000
    CONFIG_FASTBOOT_FLASH=y
    CONFIG_FASTBOOT_FLASH_MMC_DEV=1
    CONFIG_EFI_PARTITION=y
    CONFIG_ANDROID_BOOT_IMAGE=y


If use SPL, SDP need be enabled.
 
     CONFIG_SPL_USB_HOST_SUPPORT=y 
     CONFIG_SPL_USB_GADGET_SUPPORT=y
     CONFIG_SPL_USB_SDP_SUPPORT=y
     CONFIG_SDP_LOADADDR=0x40400000           # Address need change according system, choose free memory
