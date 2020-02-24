### Generate a vaild but unregistered serial
* Generate serials with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 

	```bash
	git clone https://github.com/corpnewt/GenSMBIOS
	cd GenSMBIOS
	chmod +x GenSMBIOS.command
	```

* Double click GenSMBIOS.command to run, click `1` to install `macserials` 

* then select `3. Generate SMBIOS`, and enter `iMac19,1`

* Vaildate the **Serial** on [Check Coverage](https://checkcoverage.apple.com/).

* Continue if you get a vaild serial that hasn't been registered.

### Patching the serial in your config.plist
* Modify your `/EFI/OC/config.plist` with `PlistEdit Pro` or `ProperTree`

* Convert the macserial outputs by following the underneath rules and add them into `/Root/PlatformInfo/Generic/ `

```bash
Type = SystemProductName
Serial = SystemSerialNumber
Board Serial = MLB
SmUUID = SystemUUID
```

![W9yM1sgvnh5PKeN](https://i.loli.net/2020/02/24/W9yM1sgvnh5PKeN.jpg)


