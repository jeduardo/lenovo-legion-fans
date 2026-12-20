# Lenovo Legion Fans

This project packages Linux's GameZone driver with support for the Lenovo
Legion Y720-15IKB (80VR, BIOS 4GCN38WW). This is the only tested model.

The driver reports both fan speeds through `hwmon`. It also provides one
write-only control for Extreme Cooling on both fans. It does not change fan
mode when it loads or after resume. The Y720 has no GameZone thermal
profiles or manual RPM setting.

## Build and install

The [DKMS build](dkms/README.md) requires DKMS, the kernel build tools, and
headers matching the running kernel. The kernel must build the Lenovo
GameZone driver as a module (`CONFIG_LENOVO_WMI_GAMEZONE=m`) and enable
`CONFIG_HWMON` and `CONFIG_DMI`. It must also provide compatible Lenovo WMI
helper and event interfaces. No particular Linux distribution is required.

From this directory:

```sh
sudo dkms add "$PWD/dkms"
sudo dkms build lenovo-gamezone-y720/0.1.0 -k "$(uname -r)"
sudo dkms install lenovo-gamezone-y720/0.1.0 -k "$(uname -r)"
modinfo -F signer lenovo_wmi_gamezone
sudo rmmod lenovo_wmi_gamezone  # If already loaded, after restoring automatic.
sudo modprobe lenovo_wmi_gamezone
```

DKMS uses the system's configured signing key. With Secure Boot enabled, the
kernel must trust that key. Use an existing trusted key or follow the [DKMS
key enrollment instructions][signing]. No change to Secure Boot is needed.
Build and install the module again for each new kernel.

## Use

Read the two fan speeds without administrator access using `lm_sensors`:

```sh
sensors 'lenovo_gamezone-*'
```

The fan mode control is `pwm1_enable` on the `lenovo_gamezone` hwmon device.
Find it by name since `hwmonN` can change after a reboot:

```sh
chip_name=$(grep -lFx lenovo_gamezone /sys/class/hwmon/hwmon*/name)
control=${chip_name%/name}/pwm1_enable
```

Enable Extreme Cooling to run both fans at full speed:

```sh
test -e "$control" && printf '0\n' | sudo tee "$control" >/dev/null
```

Return both fans to firmware control:

```sh
test -e "$control" && printf '2\n' | sudo tee "$control" >/dev/null
```

Only `0` and `2` are accepted. The control is write-only. The BIOS reported
Extreme Cooling off even when both fans were at full speed. The RPM readings
show the effect of a command.

## Restore the original driver

Return the fans to firmware control first. DKMS restores the original module
when the last local revision for the kernel is removed.

```sh
sudo rmmod lenovo_wmi_gamezone  # If loaded.
sudo dkms remove lenovo-gamezone-y720/0.1.0 --all
sudo modprobe lenovo_wmi_gamezone
```

## References

- [Legion Y720 Cooling Controller for Windows][windows]: Inspiration to
  investigate the Y720's GameZone fan controls.
- [legion-perf]: Inspiration to explore Extreme Cooling on Linux.
- [Linux `wmi-gamezone.c`][gamezone]: Upstream GameZone driver.

[signing]: https://github.com/dell/dkms#secure-boot
[windows]:
  https://github.com/Nu1Wijayaweera/Legion-Y720-Cooling-Controller-Windows
[legion-perf]: https://github.com/bulbashenko/legion-perf
[gamezone]:
  https://github.com/torvalds/linux/blob/master/drivers/platform/x86/lenovo/wmi-gamezone.c
