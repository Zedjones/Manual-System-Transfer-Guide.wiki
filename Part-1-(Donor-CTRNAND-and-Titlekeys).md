To start this guide, you will need two functioning 3DS consoles or a decrypted CTRNAND (Decrypt9 does this when extracting) from the donor system if it is bricked or unable to system transfer. Alternatively, you can also use nand.fat16.xorpad and just a NAND backup if you have these (you may have these files if you followed Plailect's original A9LH guide using the PC script).

### Method for Working Donor Console

#### What you need:
* Latest release of [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases)
* A donor console with A9LH or a way to access HBL on a 9.0 sysNAND or emuNAND

#### Instructions for A9LH
##### You may skip steps 1 and 2 if you've followed Plailect's guide.
1. If you're using AuReiNand, rename `Decrypt9WIP.bin` to `default.bin` and place it in `/aurei/payloads` on your SD.
2. If you're using BootCTR9, copy the `[KEY_X]` section of Plailect's [boot_config.ini](https://gist.github.com/Plailect/66566928c286de6ecf61) into your own boot_config.ini on the root of your SD.
3. Insert your SD into your system.
4. Boot while holding either L+R (AuReiNand) or X (BootCTR9) to access Decrypt9.
5. Select `Titlekey Decrypt Options`.
6. If you want to keep the legit games/themes on your sysNAND, select `Titlekey Decrypt (SysNAND)`.
7. If you want to keep the legit games/themes on your redNAND/emuNAND, select `Titlekey Decrypt (EmuNAND)`.
8. When prompted to choose a name, simply choose the default `decTitleKeys.bin` and hit A.
9. Hit B twice to return to the main menu for Decrypt9.
10. **If you are transferring from a sysNAND, follow steps 11-14. Otherwise, skip to step 16.**
11. Select `SysNAND Options`.
12. Select `Partiton Dump...`.
13. Select `Dump CTRNAND Partition`.
14. Choose the default `CTRNAND.bin` and hit A. 
15. Once this has finished, hit B twice to return to the main menu of Decrypt9.
16. **If you are transferring from a redNAND/emuNAND, follow steps 16-19. Otherwise, skip to step 22.**
17. Select `EmuNANDNAND Options`.
18. Select `Partiton Dump...`.
19. Select `Dump CTRNAND Partition`.
20. Choose the default `CTRNAND.bin` and hit A. 
21. Once this has finished, hit B twice to return to the main menu of Decrypt9. 
22. Create a folder on your Desktop (or wherever, really) called `Manual System Transfer`.
22. Hit Select to eject your SD card and copy `decTitleKey.bin` and `CTRNAND.bin` from the root of your SD into `Manual System Transfer`.

#### Instructions for HBL and 9.0 NAND
1. Copy the `Decrypt9WIP` folder from the Decrypt9 zip into /3ds/ on your SD card.
2. Boot into the Homebrew Launcher on sysNAND using Menuhax or your entrypoint of choice.
3. Select `Decrypt9WIP` in the Homebrew Launcher. 
4. Follow steps 5-22 in the instructions above. 

### Method Without Working Donor Console (assuming you have the files in the top paragraph)
1. 