
 **Tested import-export workflow for ASC armor:**
-  in Blender 2.78 Import `Anims/ASC_BODIES/ARMOR/Hum_ORGL_ARMOR.ASC` 
	use sample meshes from folder (default)
- Export as FBX 
	7.4 binary
	`-Z` forward, `Y` up
- in Maya 2027 import FBX
- (edit in maya)
- export FBX
	Selection: Armature, ZM_Skin, ZM_Skin1
	FBX File Format: 2014/2015
	Up axis: `Y`
	History: ON
	Deformed models: Skils
	Animation: OFF
-   in Blender 2.78 Import FBX
- export ASC
	- Deselect: Lamp, Camera
	- Mode: Export mesh (not animation)

Maya armor editing:
- Edit copy of mesh with history deleted
- Select copied mesh and root Bip01, Skin → Bind Skin
- Select vanilla skinned mesh and modified mesh, Skin → Copy Skin Weights