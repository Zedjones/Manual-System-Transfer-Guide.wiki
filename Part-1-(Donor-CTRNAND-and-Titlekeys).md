To start this guide, you will need two functioning 3DS consoles or a decrypted CTRNAND (Decrypt9 does this when extracting) from the donor system if it is bricked or unable to system transfer. Alternatively, you can also use nand.fat16.xorpad and just a NAND backup if you have these (you may have these files if you followed Plailect's original A9LH guide using the PC script).

### Method for Working Donor Console

#### What you need:
* Latest release of [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases)
* A donor console with A9LH or a way to access HBL on a 9.0 sysNAND or emuNAND

#### Instructions for A9LH
##### You may skip steps 1 and 2 if you've followed Plailect's guide.
1. If you're using AuReiNand, rename `Decrypt9WIP.bin` to `default.bin` and place it in `/aurei/payloads` on your SD.
2. If you're using BootCTR9, copy the `[KEY_X]` section of Plailect's [boot_config.ini](https://gist.github.com/Plailect/66566928c286de6ecf61) into your own boot_config.ini on the root of your SD and place `Decrypt9WIP.bin` in `/a9lh/` on your SD.
3. Insert your SD into your system.
4. Boot while holding either L+R (AuReiNand) or X (BootCTR9) to access Decrypt9.
5. Select `Titlekey Decrypt Options`.
6. If you want to keep the legit games/themes on your sysNAND, select `Titlekey Decrypt (SysNAND)`.
7. If you want to keep the legit games/themes on your redNAND/emuNAND, select `Titlekey Decrypt (EmuNAND)`.
8. For emuNAND, when prompted to choose a name, hit down on the D-Pad and choose `decTitleKeys_emu.bin` and hit A.
9. For sysNAND, when prompted to choose a name, hit down on the D-Pad and choose `decTitleKeys_sys.bin` and hit A.
10. Hit B twice to return to the main menu for Decrypt9.
11. **If you are transferring from a sysNAND, follow steps 11-14. Otherwise, skip to step 17.**
12. Select `SysNAND Options`.
13. Select `Partiton Dump...`.
14. Select `Dump CTRNAND Partition`.
15. Choose the default `CTRNAND.bin` and hit A. 
16. Once this has finished, hit B twice to return to the main menu of Decrypt9.
17. **If you are transferring from a redNAND/emuNAND, follow steps 16-19. Otherwise, skip to step 23.**
18. Select `EmuNAND Options`.
19. Select `Partiton Dump...`.
20. Select `Dump CTRNAND Partition`.
21. Choose the default `CTRNAND.bin` and hit A. 
22. Once this has finished, hit B twice to return to the main menu of Decrypt9. 
23. Create a folder on your Desktop (or wherever, really) called `Manual System Transfer`.
24. Hit Select to eject your SD card and copy `decTitleKeys.bin` (either sys or emu or both) and `CTRNAND.bin` from the root of your SD into `Manual System Transfer`.

#### Instructions for HBL and 9.0 NAND
1. Copy the `Decrypt9WIP` folder from the Decrypt9 zip into `/3ds/` on your SD card.
2. Boot into the Homebrew Launcher on sysNAND using Menuhax or your entrypoint of choice.
3. Select `Decrypt9WIP` in the Homebrew Launcher. 
4. Follow steps 5-22 in the instructions above. 

### Method Without Working Donor Console (assuming you have the files in the top paragraph)
#### With Decrypted CTRNAND
1. Simply create a folder on the Desktop called `Manual System Transfer` and put the decrypted `CTRNAND.bin` in the folder.
2. In addition, you can also move over the `decTitleKeys.bin` into the folder if you have it.

#### With NAND backup and nand.fat16.xorpad
1. 
