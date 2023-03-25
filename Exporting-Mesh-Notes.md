# Mesh Export Settings
- Global mesh export settings are stored in "lod0" and include things like "auto hide distance" etc.
- the "lod_level" and "mat_id" values don't matter for export, they will be generated automatically.
- If the mesh has an armature attached it will display the settings of lod0, select the armature before hitting export ( Mesh (.w2mesh) button )
- If you are just exporting a static mesh select each lod and hit export
- Meshes from blender are exported as .w2mesh.json and .w2mesh if WolvenKit.CLI.exe path is set in addon settings. You can also generate the final .w2mesh in WolvenKit by right clicking the .json.
- A WolvenKit project can be set in the Blender add-on settings in Blender preferences. Mesh exports will default to this location when the export dialog appears.
- If "Make Mod Dirs" is turned on an export directory will be created in the WolvenKit project when you hit export. Directory structure is based on the repo path you have set for the mesh. eg. "characters\models\geralt\armor\armor__viper\t_01_mg__viper.w2mesh" will create "files\Mod\Uncooked\characters\models\geralt\armor\armor__viper" in your project and name the mesh "t_01_mg__viper.w2mesh.json"
- The default folder is "Mod" but you can toggle that with "is DLC"
- when importing .w2mesh back from your project folder it will check the Raw folder for .tga before checking your main .tga texture folder set in add-on preferences.
- Only uncooked .w2mesh are exported and need to be cooked before packing mod/dlc. The uncooked files have more precise and uncompressed values. Cooked mesh buffers my be supported in the future.
![mesh export](https://user-images.githubusercontent.com/4729750/227741713-da3db87f-83b1-445c-bb38-4fb33ef4942e.jpg)

# Material Settings
Currently materials work like this as of v0.6
- in each material there is a "witcher" panel
- The "Base Path" is the path to a w2mi or w2mg, you can toggle "local" on or off to indicate if the mesh exported will generate a new instance inside the mesh with new values or just use a w2mi or w2mg directly with the default parameters those files have.
- A base game shader is represented by a group node, each connected pin from Image, Value or Vector nodes will appear in the witcher panel.
- These values can be further toggled by checkboxes next to them. Anything checked will be exported when the mesh is generated.
- Try import different meshes from the game to see different material setups.
- Many of the assigned parameters do not appear in blender preview but will appear in game. Further development of the blender base materials is needed. These material groups are found in witcher3_materials.blend in the add-on root folder.
![material](https://user-images.githubusercontent.com/4729750/227614530-60bc70b2-6625-4426-a552-c6a351aa488b.jpg)
