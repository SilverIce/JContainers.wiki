> This is a WIP page

### Domains Feature

##### The Purpose

- Automatic removal of JContainers' data on per-mod basis. A mod stores its data in a domain. Next time a save file loaded the domain and its data which belongs to the mod won't be loaded if the mod is not installed.
- Reduces the chances that an author will erroneously mess someone else's data stored in another JContainers' domain.

The Domain is isolated, standalone sandbox, non-shared (the data is stored in a SKSE co-save file), modder's personal storage of JContainers' data. The feature enables automatic removal of the data stored in a domain once a mod linked to the domain gets uninstalled. Every domain is virtual, self-sufficient copy of JContainers. You can't transport your data across domains (unless use file-system to transport the data - `JValue.writeToFile`/`readFromFile`).

##### How to create a domain:

Rename `JContainers_DomainsExample.psc` into `AnyFilename.psc` (change the script name also), compile it and distribute with your mod. Put an empty `AnyFilename` folder into `Data/SKSE/Plugins/JCData/Domains/`. Import `AnyFilename` script into your Papyrus scripts. Find and replace JXXX.yyyy with JXXX_yyyy. For instance, `JArray.object()` should be replaced with `JArray_object()`. Some functions (the ones, declared in JContainers.psc) can not belong to any domain, and `JContainers_DomainsExample.psc` won't declare them.

Example of the mod that use domain - https://github.com/SilverIce/PosePicker/commit/38d09404bb8db6c8e07548650bb327a445c452fd



