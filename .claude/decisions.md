# Zámerné rozhodnutia – pri audite a review nehlásiť

- **Stems tlačidlá podľa verzie Mixxxu:** Bez SHIFT prepínajú na Mixxx 2.6+ pri skladbe so stems iba inštrumentál (ľavé) a iba vokály (pravé), inak (Mixxx 2.5 alebo skladba bez stems) sú to Brake a Spinback. So SHIFT sú to vždy Brake a Spinback, aby ostali dostupné aj pri skladbách so stems. Mapovanie má fungovať na 2.5 aj 2.6, preto ostáva `mixxxVersion="2.5"` a detekcia `stem_count` v init (`_controlExists`, `stemsAvailable`), aj keď na 2.5 vypíše jedno varovanie. `versionadded` 2.6.0 v manuáli je verzia, s ktorou mapovanie vyjde. Nenavrhuj prechod na čisté 2.6 ani zjednotenie verzií.
- **Veľkosť slučky na SHIFT + okraj jogu:** Zmena veľkosti aktívnej slučky (½, ×2) je na SHIFT + okraj jogu, 64 tickov na krok (overené na ovládači).
- **SHIFT + BEATMATCH GUIDE (`0x93 0x01`) je nenamapované:** Ostáva voľné. Assistant a crossfader posielajú so SHIFT tú istú správu ako bez neho (`0x90 0x03`, `0xB0 0x00`), SHIFT variantu teda nemajú a žiadnu pre ne nenavrhuj. Ľavý aj pravý SHIFT sa správajú rovnako.
- **Chytený Brake ostane stáť:** Chytenie jogu počas Brake zastaví skladbu natrvalo (ako gramofón s vypnutým motorom), počas Spinbacku hrá po pustení ďalej. Má sa správať ako reálna platňa.
- **Názov skriptu `.scripts.js`:** Skript sa volá `Hercules-DJControl-Inpulse-200-MK3.scripts.js` s bodkou, hoci väčšina mapovaní v Mixxxe má `-scripts.js`.
- **URL manuálu vracia 404:** `manual.mixxx.org/latest/en/hardware/controllers/hercules_djcontrol_inpulse_200_mk3.html` v hlavičke XML a JS nefunguje, kým nie je zlúčený PR do mixxxdj/manual. Vzor URL je správny.
- **Logistika PR sa nehodnotí:** Vlákno na fóre Mixxx a odkaz `<forums>` v XML riešim sám, audit kontroluje iba kód.
