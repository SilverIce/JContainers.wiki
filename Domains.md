> This is a WIP page

### Domains Feature

##### The Purpose

- Automatic removal of JContainers' data on per-mod basis. A mod can store its data in its own domain. Next time a save file loaded the domain and its data which belongs to the mod won't be loaded if the mod is not installed.
- Reduces the chances that an author will erroneously mess someone else's data stored in another JContainers' domain.

The Domain is isolated, standalone sandbox, non-shared (the data is stored in a SKSE co-save file), modder's personal storage of JContainers' data. The feature enables automatic removal of the data stored in a domain once a mod linked to the domain gets uninstalled. Every domain is virtual, self-sufficient copy of JContainers. You can't transport your data across domains (unless use file-system to transport the data - `JValue.writeToFile`/`readFromFile`).

##### How to create and use a domain

- Rename the `JContainers_DomainsExample.psc` (the file is distributed with JContainers) into `AnyFilename.psc` (edit the file to change the script name also), compile the script and distribute both PEX ad PSC files with your mod.
- Put an empty `AnyFilename` folder into `Data/SKSE/Plugins/JCData/Domains/`. Distribute the folder with your mod as well.
- Import `AnyFilename` script into your Papyrus scripts.
- Find and replace `JXXX.yyyy` with `JXXX_yyyy`. For instance, `JArray.object()` should be replaced with `JArray_object()`. Note that the functions from `JContainers.psc` do not belong to any domain, and their usage should not be changed (and `JContainers_DomainsExample.psc` simply doesn't declare them).

Example of the mod that enables use of domain feature - https://github.com/SilverIce/PosePicker/commit/38d09404bb8db6c8e07548650bb327a445c452fd



