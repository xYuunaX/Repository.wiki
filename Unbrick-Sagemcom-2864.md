Unbrick a Sagemcom 2864:
1) Download [Tftpd32](http://www.softpedia.com/get/Internet/Servers/FTP-Servers/Tftpd32.shtml). This instead of other TFTP options because it contains a DHCP server.
2) Obtain a copy of a sagemcom firmware and rename it kernel.img
3) Give your computer a static IP like 192.168.1.25
3) In Tftpd32 Settings, set up the DHCP server details: IP pool start 192.168.1.2, WINS/DNS 192.168.1.1, Default router 192.168.1.1, Mask 255.255.255.0
4) Point Tftpd32's TFTP server to the directory containing your kernel.img file
5) Hold the factory reset button in on the Sagemcom 2864 and then plug it in. Still holding the reset button for a couple more seconds you should see the LEDs come on three at a time in a funny blinky pattern--this is firmware rescue mode
6) The modem should request a DHCP address from Tftpd and then download kernel.img
7) To get the modem to sync, you may have to factory reset the modem after it reboots. You may have to reapply the firmware rescue procedure a second time. Eventually it will sync
8) If you see the @ LED blink red, the modem is downloading updated firmware, so don't unplug it!!

Bridge Mode:
`conf set /dev/br0/enslaved/eth2.35/stp 0`
`conf set /dev/br0/enslaved/eth2.35/def_vlan 1`
`conf set /dev/br0/enslaved/eth2.35/vid 1`
`conf set /dev/br0/enslaved/eth2.35/tagged 0`
`conf del /dev/ppp0`
`conf del /dev/ppp1`
`conf del /dev/ppp2`
`conf set /dev/br0/dhcps/enabled 0`
`conf set /fastpath/enabled 0`
`conf set /dev/br1/enabled 0`
`conf set /fw/enabled 0`
`conf ram_set /dev/br1/volatile_enabled 0`
`conf reconf 1`
`system reboot`