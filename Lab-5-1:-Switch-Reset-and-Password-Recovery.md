---
### `Restoring Catalyst 3750 to Factory Defaults`
---
##### 1) Connect the Cisco 3750 Switch to the workstation using a console cable then connect from the workstation through the minicom,
##### 2) With the cable still connected physically, and while still connected through the minicom,
##### 3) Turn the switch off then hold the "mode" button on the switch before turning it back on
##### 4) After about 15 seconds, the output below will be displayed:
`The system has been interrupted prior to initializing the flash filesystem. The following commands will initialize the flash filesystem, and finish loading the operating system software: flash_init / load_helper / boot`

---
##### Once this is done, the switch should be booted into recovery mode. From here it is necessary to mount "flash" to work with the config files.
`flash_init` This command will initialize (mount) the flash file system.
##### Next step is to show the contents of the flash file system.
`dir flash:` This command displays the flash filesystem contents
##### From here, you can delete both the `flash:config.txt` file and the `flash:vlan.dat` file. Once this is done, type `boot` to initiate the boot using a now factory-reset configuration. Type `N` for entering setup.
---
### `Resetting Password on Catalyst 3750`
---
##### 1) Power off the switch, then power it back on while holding the "Mode" button for about 15 seconds
##### 2) Follow the steps written out below:
`rename flash:config.text flash:config.old` This will copy the config file (DON'T DELETE IT) \
`boot` This will load the switch under default configuration (type N to decline setup wizard)
##### 3) From here, it is possible to access the different switch modes (enable, config t, etc.) but there is no switch configuration loaded.
`Switch# rename flash:config.old flash:config.text` Rename the config file back to its original `.text` extension.
##### 4) Now use this former configuration file and set it as the running config file.
`Switch# copy flash:config.txt system:running-config`
##### 5) From here, it is possible to overwrite whatever passwords were forgotten / lost.
`Switch# config t` \
`Switch(config)# enable secret <new secret>` \
`Switch(config-line)# line con 0` \
`Switch(config-line)# password <new console password>`
##### 6) To save the changes, use `copy run start`
##### 7) Reboot the switch `reload`

