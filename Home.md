Welcome to the SSEShaderTools wiki!

# Method to try to fix black shaders
See https://github.com/alandtse/SSEShaderTools/issues/1 for full context.

So I've zipped up 3dmigito as a [zip file](https://github.com/alandtse/SSEShaderTools/releases/download/aers2021-05-08/3dmigito-x64.7z). You need access to your numpad 1-2 to cycle through shaders and then numpad 3 to mark a shader to dump.

I'd suggest creating a minimal profile with Parallax for both SSE/VR. Mine only has:

1. [3dmigito](https://github.com/alandtse/SSEShaderTools/releases/download/aers2021-05-08/ShaderTools-VR-2021-05-08.7z). This needs to be unzipped directly in the SkyrimVR directory like an ENB. In vortex you can set it's Mod Type as an Engine Injector. You know it's running because you'll see Green text on the main menu on the top center (on your desktop screen).
2. EngineFixes [SE](https://www.nexusmods.com/skyrimspecialedition/mods/17230) /[VR](https://github.com/alandtse/EngineFixesVR/releases/download/2021-08-18/EngineFixesVR_2021-08-21_parallax_part1.7z) depending on version
3. Parallax ShaderPatch [SE](https://www.nexusmods.com/skyrimspecialedition/mods/31963)/[VR](https://github.com/alandtse/SSEShaderTools/releases/download/aers2021-05-08/ShaderTools-VR-2021-05-08.7z)
4. [Parallax Mesh Patch Collection](https://www.nexusmods.com/skyrimspecialedition/mods/50027)
5. Whatever Parallax mods you want to test. (I have Skyrim 3d Trees/Plants/ [Wizkid Parallax Farmhouses](https://www.nexusmods.com/skyrimspecialedition/mods/39185)/ whatever).

**Dumping the bad VR Shader**
1. Launch VR with everything enabled.
2. Find a black texture.
2. Hit numpad 2 until that texture is disabled (the black should disappear and be replaced by a grey texture). Numpad 1 scrolls backwards.
3. Hit numpad 3 to mark the texture.
4. Exit game or alt-tab, and search `SkyrimVR/d3d11_log.txt `for "marked". You want to find the hash you marked and dumped.
```
>>>> pixel shader marked: pixel shader hash = f9f23f8fbb4061df
```
5.  Find dumped HLSL file in `SkryimVR/ShaderFixes` In this case it'd be called `f9f23f8fbb4061df-ps_replace.txt`.  You can rename it to help identify which object it was (in case someone needs to find that shader again). For example, `river camp tree stump.hlsl`
 
**A. Identify the TechniqueID of the bad shader**
Since we just dumped the defective shader, this file will help us map the technique ID because it's labeled by aers in his mod if we can find the same shader (`data/skse/plugins/shaders/`. 

There are two options:

I. For someone with coding experience, compare the dumped shader with the list of aers shaders. It's not an exact match since one is a decompiled shader. I typically highlight snippets and then search across all files in the shader directory to narrow down potential matches for a manual compare. You can then confirm it's the right shader by renaming the file in `data/skse/plugins/shaders` to a different extension so it won't load. It'll revert you to the original shader which shouldn't be black. 

II. Binary searching by disabling half the shaders until you find the one that removes the black. You'll be moving file between three directories (shader, quarantine, done). Steps are:
1. Move half the shaders out of the shaders directory to quarantine.
2. Restart Skyrim and look at the object.
   3a. If object is still black, it's still in the shaders directory. Move the quarantine group to the done directory.  Go to 1. 
   3b. If object is not black, it's in the quarantine directory. Move the shaders group to the done directory. Move half the quarantine group back to shaders.  Go to 2.
   3c. You only have 1 shader in the shader directory and it's black. Congrats, you found it.

**B. Dump the original VR shader we'll need to fix.**
Repeat the dump process above in VR for the same object but disable the Parallax Shader patch. This will dump the original VR shader that we will need to fix.  Make sure it's labeled to map to the bad shader file we did earlier until we find the actual Technique ID. Then we can match the aers naming.

**C. Figure out how aers fixed it in SSE**
In SSE, turn off the shader patch and dump the original shader for that object. Since we have the Technique ID, we can find the fixed shader and compare the two to see what fixed it in SSE and see if it's the same fix in VR. However, it's perfectly possible the fix won't be the same. 

**D. Find fix in VR**
Either aers's fix will work, or someone will have to play with the original VR code we found in B and replicate the fix.

**E. Apply D to all dumped original VR shaders**.
This is just replicating the fix across all the original dumped shaders. I expect once we figure out what has to change, it should be possible to replicate across all 81 shaders.

