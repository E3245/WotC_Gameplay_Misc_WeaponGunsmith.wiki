This is a setup tutorial in the editor on how to make a weapon work with the gunsmith system.

# Prerequisites
You will need to either compile the gunsmith mod or copy the Mod directory the Steam Workshop folder, `steamapps\workshop\content\268500\2955558771\`. You will also to copy the mod's `\Script` folder to the SDK's `\Script` folder.

# Setting Up the Meshes
In Blender or other 3d program, you must have all the of the parts separated and with a root bone. All parts means **ALL PARTS** (Receiver, Barrel, Handguard, etc.). I would recommend against having skeletal meshes with offsets (like the base X2/WotC weapons) if you plan on expanding the mod later or allowing other mods to add to your weapon.

This mod does not support static meshes as it adds more complexity to the archetype.

You also will need a skeletal mesh that contains only the `Root` bone with a socket for the receiver. The receiver will dictate where the barrel, magazine, stock, optics, reargrip, etc. will go, if you prefer. I would recommend this route as most games such as Call of Duty: Modern Warfare (2019) follow this template for most weapons.

You add a small cube in the scene and rig it to the root bone, then in the editor, you apply the Hidden material (`Material'HumanShared.Materials.Hidden'`) to it to prevent it from rendering. You will assign this to the archetype's skeletal mesh component.

# Creating the Archetype in the Editor
In the editor, follow the instructions to add the `XComWeapon_Gunsmith` archetype to your package.

1. Open the Content Browser, then move to the "Actor Classes" tab.
1. Uncheck "Placeable Classes Only".
1. Check "Use 'Actor' As Parent".
1. Search for "Weapon". You should see `XComWeapon_Gunsmith` in the chain, right click -> Create Archetype...
1. Find the package you want to add it to or create a new one by typing in the name
1. Set the name of the archetype
1. Press the OK Button. You should save the package right after to prevent data loss.

This has functionality and components that are necessary for the weapon to appear correctly, both in-game and in cutscenes. You should open any of the vanilla XComWeapon archetypes such as `XComWeapon'WP_AssaultRifle_CV.WP_AssaultRifle_CV'` and copy the settings over to the newly created archetype. 

Copy assets such as weapon animations, particle systems, sound cues and waves, etc. to the same package. You can also keep these in their own packages if you prefer. Just make sure when re-opening the editor, you open this package first. For cooking, I would suggest placing these in the SDK's Content folder to always have this loaded to save time and for the cooker to package this UPK when compiling.

# Weapon AnimSets
All parts should have their own AnimSets if necessary. They shall share the same name as the ones found in `AS_AssaultRifle`, `AS_SniperRifle`, etc.

# Character AnimSets
You will need to replace the Animsequence called `AnimNotify_PlayWeaponAnimation` with `AnimNotify_PlayWeaponAnimation_GS` for weapon animations on gunsmith weapons so that all parts will play animations. If this is skipped, the animations will still play, though the gunsmith parts will not play animations.

# Projectiles
As with the archetype, you will need to do the same method to add a custom projectile archetype, `X2UnifiedProjectile_Gunsmith`. You will need to open `X2UnifiedProjectile'WP_AssaultRifle_CV.PJ_AssaultRifle_CV'` or your preferred projectile archetype and copy the data over to the new one.

You will need to nullify the FireSound in `Projectile Sound Effect Settings` as the Gunsmith mod has it's own method for dynamic SoundCues.
