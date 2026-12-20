# GameZone DKMS build

The driver is based on Linux stable `v7.3.9` (commit
`d88db0afbbce4f1e9d73fcd16ec4ed872b6a5bc5`) and is distributed under
`GPL-2.0-or-later`. DKMS builds `wmi-gamezone.c` directly.

DKMS builds against the selected kernel's headers. It replaces only the
GameZone module. The kernel's Lenovo WMI helper and event drivers stay in
place. Older kernels that lack the GameZone driver or its WMI interfaces
need a separate backport. See the [project README] for install, use, and
rollback steps.

[project README]: ../README.md
