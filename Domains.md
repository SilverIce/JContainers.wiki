> This is a WIP page

### Domains Feature

The Domain is isolated, standalone sandbox, non-global (the data is stored in a SKSE co-save file), personal storage of JContainers' data, created by a mod author for personal (or non-personal) use. The feature enables automatic removal of the data stored in a domain once a mod linked to the domain gets uninstalled. Every domain is virtual, self-sufficient copy of JContainers. You can't transport your data across domains (unless transport via files using `JValue.writeToFile`/`readFromFile`).

Example of the mod that use domain - https://github.com/SilverIce/PosePicker/commit/38d09404bb8db6c8e07548650bb327a445c452fd

Purpose:

- Automatic cleanup. Next time a save file loaded a domain and its data which belongs to some mod won't be loaded if the mod is not installed.
- Reduces the chances that an author will erroneously mess someone's else data.

