## Dual Boot (Windows)

### Config 
#### Config Entry
```
Root/Misc/Entries
```
#### Properties

-  `Comment` ：Comment for the key

-  `Enabled` ：Entry switch

-  `Name` ：Name shown on OpenCore Boot 

-  `Path` ：Absolute directory path to Window Boot Manager

#### Example 1：Windows Boot Manager Path (unique on every build)

  ```
PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)/NVMe(0x1,B2-EF-89-44-4A-44-1B-00)/HD(2,GPT,28F2E5DC-DD77-4FBA-A4AE-707A6E74AE21,0x64800,0xFA000)/\EFI\Microsoft\Boot\bootmgfw.efi
  ```

### How to find your Windows EFI path
