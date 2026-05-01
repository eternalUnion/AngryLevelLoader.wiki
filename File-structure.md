# Angry file structure

Angry files come in several versions with reverse compatibility (to some extent). You do not need to know the full structure to use the assembly, but it is provided for referencing purposes. Below is the structure of a version 7 (fraud update) angry file:

```
Extension: `.angry`
Encoding: `ZIP archive`
Contents of the archive:
| <first 16 digits of bundle guid>_monoscripts.bundle
| bundle_assets_all.bundle
| bundle_scenes_all.bundle
| catalog.json
| data.json
| icon.png
| LevelThumbnails
| | <md5 hash of level id>.png
| | ...
```

`data.json` stores metadata about the bundle and its levels. `icon.png` and `LevelThumbnails` provide preview images for the user interface. Using these files together, bundles can be shown in game without loading all the assets to the memory.

## data.json -- AngryBundleData/AngryLevelData

This file is dual of `RudeBundleData/RudeLevelData`, which are scriptable objects present in the addressable assets of the file. The reason this json object resides in the archive alongside the scriptable object is to enable Angry to show the bundle in game without loading the addressables catalog (see above).

# Identification

Bundles are distinguished using a GUID. This is a 128 bit number that is randomly generated upon creation of the bundle on Rude level editor. Bundle GUID can be used to match a locally installed level to an online level. If a local level and an online level have the same GUID, both are the same bundle. For this reason, Angry cannot load two files with the same GUID.

Different versions of the same bundle are distinguished using buildHash. This is a 128 bit number that is randomly generated upon building the bundle on Rude level editor. Thus, build hash changes with each build while bundle GUID always remains the same. Build hash can be used to check for bundle updates by comparing the local hash with the latest hash in online levels catalog.

Levels are identified using a string called `uniqueId`, which I usually refer to as `levelId`. This field is used to identify the level inside the save file and leaderboards. No two level should share the same id. Otherwise, leaderboards collide and behavior of some scripts provided by Rude are undefined.