
Steps:
1. in Blender 2.78 import body/armor ASC, for example `hum_body_Naked0.ASC`
2. import head ASC, for example `Hum_Head_Pony.ASC` (link root of imported objects to a bone `Bip01 Head`)
3. Export as FBX 
	7.4 binary
	`-Z` forward, `Y` up
	Add leaf bones: OFF
4.  If export crashes, change Object to Data for all material slots (https://projects.blender.org/blender/blender-addons/issues/49873)
5. Import FBX to Maya (scale 0.01, meters to cm), relink materials if needed



