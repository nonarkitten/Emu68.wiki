Welcome to the Emu68 wiki!

## BeagleBone Black Set-up Instructions

1. Download the latest Debian IoT build for the BeagleBone Black
2. Extract the .xz file so that you have a ~4GB file ending in .img
3. Install and use Win32DiskImager to burn this onto a microSD card that is 4GB or larger (I would recommend getting the largest card you can reasonably afford dur to issues with wear-levelling; plus we want some play room).
4. Connect the FTDI cable and power via the barrel jack or the mini USB 2.0 port
5. Insert the microSD and power on the BBB while pressing the BOOT button -- this will force the system to boot from the SD and not the internal eMMC (this might not be necessary on newer systems)
6. Log in with the default debian:temppwd account
7. Reenable root because typing sudo a hundred times a day is a PITA
 - type sudo passwd root and enter a password
 - ppen /etc/ssh/sshd_config and change the following line:
    from: PermitRootLogin without-password
    to: PermitRootLogin yes
 - restart your SSH server /etc/init.d/ssh restart
 - this allows you to use WinSCP to navigate and edit files
8. Expand the file-system using sudo /opt/scripts/tools/grow_partition.sh
9. Reboot and log in as root
10. git clone https://github.com/nonarkitten/Emu68.git
11. git submodule update --init --recursive