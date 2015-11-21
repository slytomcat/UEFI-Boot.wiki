# Welcome to the UEFI-Boot wiki! #

Russian Wiki version is availbe at: http://help.ubuntu.ru/wiki/uefiboot

UEFI-Boot is a simple project that focused on ladng Linux kernel directly from UEFI firmware without need in any bootloader.

Fact 1:
UEFI provides an ability to load several OSes or utilities via number of boot options.

Fact 2:
Any Linux kernel that has been buit with UEFISTUB option (at the moment it is standard options for many distributions, including Debian, Ubuntu, SUSE and many others) can be loaded directly from UEFI boot option. 

Sum both facts together... Yes, the big question appears - "what for a bootloader is requered now?"   

Consider additionaly the fact that Debian based distributions uses Shim for SecureBoot loading of GRUB, and then GRUB (finally) loads kernel. This chain of loaders seems for me as full mess.

[to be continued] 

  