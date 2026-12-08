# ISR Auto Provisioning

[ciscortr.cfg](ciscortr.cfg) is a boostrap file meant for auto-provisioning of Cisco ISR 1100 and Catalyst 8300 series platforms via USB. The purpose of this project is to automate the provisioning of devices within restrictive environments and is accomplished by leveraging an Embedded Event Manager applet within the bootstrap file. "Provisioning" within the context of this project includes software installation and device configuration.

## Disclaimer

This is an early work in progress.
Yes, I know a Cat 8300 is not an ISR. Inter-platform portability was a later addition.

## Supported Platforms

| Platform | IOS XE filename formats (bundle mode) |
| --- | --- |
| Cisco ISR 1100 | `c1100-universalk9.<version>.SPA.bin` |
| Cisco Catalyst 8300 | `c8000be-universalk9.<version>.SPA.bin` |

The router must be running a supported `.bin` from `bootflash:` in bundle mode. Use a USB drive that IOS XE mounts as `usb0:`. Allow enough free space in bootflash for the backup of the running image and the staged image.

## Prepare the USB Drive

1. Format the flash drive as FAT32
2. Put `ciscortr.cfg` in the USB root. Do not rename it.
3. Put the intended platform image in the USB root. Do not rename it.
4. Use one matching image per platform. The applet uses the first matching entry returned by the directory listing.

## Provisioning Process

1. Power off the router.
2. Insert the USB drive into an ISR 11xx or Catalyst 83xx that has no configuration.
3. Power on the router.

The router will populate the running configuration with the contents of `ciscortr.cfg` which contains the applet.

The applet will execute after 15 seconds and run for up to 600 seconds. The reload helper erases startup-config before rebooting.


The applet performs these steps in order.

1. Sets `file prompt quiet` for file operations.
2. Creates `bootflash:/BACKUP` if needed. It identifies the running IOS XE image from `show version` and copies it to `BACKUP` if the file is absent there.
3. Finds a USB image for the hardware platform. If bootflash already contains an image file of the same filename and byte count, the applet exits. Otherwise, it compares versions and proceeds only if the USB image is newer.
4. Copies the newer image to `bootflash:/` and checks the reported copy byte count against the USB listing. It sets the new bundle as the sole boot target. The `USB_PROVISION_RELOAD` helper checks that the old bundle and its `BACKUP` copy have the same byte count, removes `USB_BUNDLE_PROVISION`, and saves the running configuration. It then deletes the old bundle from the bootflash root, verifies its absence, and runs `write erase`. The helper confirms the erase prompt, waits for the IOS XE erase completion message, and declines any request to save the configuration during reload. The backup copy remains in `bootflash:/BACKUP`. Check `show version` after the reload to confirm which image booted.

## Verify and Troubleshoot

```text
show version | include System image file is
dir usb0:
dir bootflash:/
dir bootflash:/BACKUP
show logging | include USB-PROV
```

- **No matching IOS XE image found.** Check `dir usb0:` for the exact filename, byte count, and platform prefix. The applet logs the image family it expects.
- **Backup or copy failed.** Check available bootflash space and the listed source files. The applet exits if the backup or image copy fails its output check, or if the IOS image copy reports a different byte count.
- **Image already exists.** The filename and byte count matched, so the applet skipped the image copy and reload. The backup step runs before this check.

## General Info

Image files and TAR files are ignored by Git. Supply the IOS XE image when preparing the USB drive.
