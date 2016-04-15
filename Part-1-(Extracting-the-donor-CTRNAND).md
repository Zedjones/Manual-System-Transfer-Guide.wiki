To start this guide, you will need two functioning 3DS consoles or a decrypted CTRNAND (Decrypt9 does this when extracting) from the donor system if it is bricked or unable to system transfer. Alternatively, you can also use nand.fat16.xorpad and just a NAND backup if you have these (you may have these files if you followed Plailect's original A9LH guide using the PC script).

### Method for Working Donor Console

#### What you need:
* Latest release of [Decrypt9](https://github.com/d0k3/Decrypt9WIP/releases)
* A donor console with A9LH or a way to access HBL on a 9.0 sysNAND or emuNAND

#### Instructions for A9LH
##### You may skip steps 1 - x if you've followed Plailect's guide.
1. If you're using AuReiNand, rename `Decrypt9WIP.bin` to `default.bin` and place it in `/aurei/payloads` on your SD.
2. If you're using BootCTR9, copy the `[KEY_X]` section of Plailect's [boot_config.ini](https://gist.github.com/Plailect/66566928c286de6ecf61) into your own boot_config.ini. 



