# ISR Auto Provisioning

[ciscortr.cfg](ciscortr.cfg) is a boostrap file meant for auto-provisioning of Cisco ISR 1100 and Catalyst 8300 series platforms via USB. The purpose of this project is to automate the provisioning of devices within restrictive environments and is accomplished by leveraging an Embedded Event Manager applet within the bootstrap file. "Provisioning" within the context of this project includes software installation and device configuration.

## Disclaimer

This is an early work-in-progress. `ciscortr.cfg` does not set the boot configuration or save any configuration changes at this time. Regardless, use at your own risk.
Yes, I know a Cat 8300 is not an ISR. Inter-platform portability was a later addition.

## Supported Platforms

| Platform | IOS XE filename formats (bundle mode) |
| --- | --- |
| Cisco ISR 1100 | `c1100-universalk9.<version>.SPA.bin` |
| Cisco Catalyst 8300 | `c8000be-universalk9.<version>.SPA.bin` |

The router must be running a supported `.bin` from `bootflash:` in bundle mode. Use a USB drive that IOS XE mounts as `usb0:`. Allow enough free space in bootflash for the TAR and extracted files, the backup of the running image, and the staged image.

## Prepare the USB Drive

1. Format the flash drive as FAT32
2. Put `ciscortr.cfg` in the USB root. Do not rename it.
3. Put the intended platform image in the USB root. Do not rename it.
4. If the deployment uses a provisioning archive, put its `.tar` file in the USB root. Use three or four letters followed by one or more digits, such as `abc99.tar` or `abcd99.tar`.
5. Use one matching archive and one matching image per platform. The applet uses the first matching entry returned by the directory listing.

## Provisioning Process

1. Power off the router.
2. Insert the USB drive into an ISR 11xx or Catalyst 83xx that has no configuration.
3. Power on the router.

The router will populate the running configuration with the contents of `ciscortr.cfg` which contains the applet.

The applet will execute after 15 seconds and run for up to 600 seconds. It reloads after the image copy is verified and the new boot configuration is saved.


The applet performs these steps in order.

1. Sets `file prompt quiet` for file operations. If it finds a matching TAR, it copies the archive to `bootflash:/`, replacing a same-named archive, and extracts it into `bootflash:/`. If no TAR matches, it continues.
2. Creates `bootflash:/BACKUP` if needed. It identifies the running IOS-XE image file from `show version` and copies it to `BACKUP` if a it does not exist there.
3. Finds a USB image for the hardware platform. If bootflash already contains an image file of the same filename and byte count, the applet exits. Otherwise, it compares versions and proceeds only if the USB image is newer.
4. Copies the newer image to `bootflash:/` and checks the reported copy byte count against the USB listing. It sets the new bundle as the sole boot target and verifies the entry. The `USB_PROVISION_RELOAD` helper checks that the old bundle and its `BACKUP` copy have the same byte count, removes `USB_BUNDLE_PROVISION`, and saves the configuration. It then deletes the old bundle from the bootflash root and verifies its absence before reloading. The backup copy remains in `bootflash:/BACKUP`. The helper remains configured and exits if the provisioning applet is absent. Check `show version` after the reload to confirm which image booted.

## Verify and Troubleshoot

```text
show version | include System image file is
dir usb0:
dir bootflash:/
dir bootflash:/BACKUP
show logging | include USB-PROV
```

- **No matching IOS XE image found.** Check `dir usb0:` for the exact filename, byte count, and platform prefix. The applet logs the image family it expects.
- **Backup or copy failed.** Check available bootflash space and the listed source files. The applet exits on a TAR, backup, or image copy that fails its output check, or when the IOS image copy reports a different byte count.
- **Image already exists.** The filename and byte count matched, so the applet skipped the image copy and reload. The TAR and backup steps run before this check.

## General Info

Image files and TAR files are ignored by Git. Supply deployment archives and IOS XE images when preparing the USB drive.

TAR files can contain anything. Example contents could be a startup conifg file, TCL script files, etc.
