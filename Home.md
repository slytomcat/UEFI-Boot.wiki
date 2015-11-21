# Welcome to the UEFI-Boot wiki! #

UEFI-Boot is a simple project that focused on loading Linux kernel directly from UEFI firmware without need in any bootloader.

Russian Wiki version is availbe at: http://help.ubuntu.ru/wiki/uefiboot

## Preabule ##

Fact 1:
UEFI provides an ability to load several OSes or utilities via number of boot options.

Fact 2:
Any Linux kernel that has been built with UEFISTUB option (at the moment it is standard options for many distributions, including Debian, Ubuntu, SUSE and many others) can be loaded directly from UEFI boot option.

Sum both facts together... Yes, the big question appears - "what for a bootloader is required now?"

Consider additionaly the fact that Debian based distributions (at least) uses Shim for SecureBoot loading of GRUB, and then GRUB (finally) loads the kernel. This chain of loaders seems for me as full mess.

You can think that the chain UEFI - Shim - GRUB - Kernel is required for computer initializing in  SecureBoot mode. But it's not true - kernel itself can be signed to be loaded in SecureBoot mode. And even more: Ubuntu repository provides already signed kernels via linux-signed-generic package. Those kernel signed by Canonical key (by the same as GRUB signed). And adding the Canonical key to UEFI db keys list can allow loading the signed kernel directly by UEFI.

## Lets cut the chain ##
Lets shorten the chain to UEFI - kernel. There are a few methods wich can give us such solution.
   

[to be continued] 

  