# DIAMOND UMA - TOON SHADERS
By: BobDoleOwndU

## Description
A custom port of Umamusume's toon/anime shaders for MGSV. Supports: toon shading, specular highlights, emissive, environment map reflection, nose/cheek pretense, eye highlights, outlines, and 6-band color masking.

## Shader Descriptions
### diauma_toon
General purpose toon shader, usually used for a character's body. If you aren't sure which shader to use, just use this one.

### diauma_toon_eye
Used for a character's eyes. Has support for for two highlight textures. (A third highlight texture slot exists, but is unused. Umamusume only uses this third slot in special situations, but I added it for accuracy.)

### diauma_toon_face
Variant of diauma_toon made specially for the face. The main difference is that this shader can do nose/cheek pretense. If you aren't using the pretense feature, diauma_toon will probably be the better option.

### diauma_toon_hair
Variant of diauma_toon for hair. Mostly the same as diauma_toon. The main difference being that this shader projects its normals out spherically to smooth out the toon shading.

### diauma_toon_outline
The outline shader. Makes use of a duplicate mesh with flipped normals. The mesh is then extruded outwards by the shader to draw the outline.

### diauma_toon_zekken
Shader specifically for Umamusume's racing bibs. You'll likely never want or need to use this unless you're specifically porting an Umamusume model with a racing bib. It's again mostly the same as diauma_toon, but doesn't use six-band color masking, and has hardcoded UVs to draw the number texture in the correct place.

### diauma_3ddf_blin
An edited version of fox3ddf_blin, which has support for the TripleMaskMap's blue channel cutoff on a deferred shader mesh. It's unlikely you'll need to use this, but it's there in case you do.

## Texture Descriptions
### DiffuseMap
Standard diffuse texture. Drawn on lit areas of the character.

![](https://i.imgur.com/XF6Ejty.png)

### TripleMaskMap
Triple purpose mask utilizing the red, green and blue channels.

**General**:
![](https://i.imgur.com/8XUwhKW.png)
* **Red**: Shadow mask. Dark areas will always use the shadow (ToonMaskMap) texture.
* **Green**: Specular mask. Specular highlights are applied to the bright areas.
* **Blue**: Cutoff mask. Blue areas with values lesser than the cutoff value will be discarded.

The face shader instead uses the green channel for the nose and cheek pretense.

**Face**:

![](https://i.imgur.com/q7Sd4jh.png)
* **Red**: Shadow mask. Dark areas will always use the shadow (ToonMap) texture.
* **Green**: Values >= 0.51 are the mask for the cheek pretense, while values <= 0.49 are the mask for the nose pretense.
* Blue is unused in the face shader, as Umamusume normally uses it as the mask for applying the blue shadow to the face like in the famous King Halo reaction.

![](https://i.imgur.com/c7q8jCP.png)

### OptionMaskMap
Another triple purpose mask.

**General**:

![](https://i.imgur.com/jQlsTGe.png)

* **Red**: Unusued.
* **Green**: EnvMap mask. Used for simulated reflections.
* **Blue**: Rim light mask.

The face shader does make use of the red channel.

**Face**:

![](https://i.imgur.com/bgCgPij.png)

* **Red**: Specular mask.
* **Green**: EnvMap mask. Used for simulated reflections.
* **Blue**: Rim light mask.

### EnvMap
Grayscale texture used for simulated reflections. Masked with the OptionMaskMap's green channel.

![](https://i.imgur.com/kweuMYj.png)

### ToonMap
The dark diffuse shadow texture. Drawn on unlit areas of the character.

![](https://i.imgur.com/9UbwwSu.png)

### EmissiveTex
SRGB emissive texture for adding glowing bits to the character.

![](https://i.imgur.com/mwQIzCI.png)

### MaskColorTex
6-band color mask texture for dynamically adding colors to a model's diffuse and toon textures. Specified using the PackedMask(Toon)Color parameters.

![](https://i.imgur.com/cTjbG0M.png)

**How it works**: Each color channel on the texture is split between low values <= 0.49 and high values, >= 0.51. The 1 colors are then applied to the low values, while the 2 colors are applied to the high values.

* **R <= 0.49**: PackedMask(Toon)ColorR1
* **R >= 0.51**: PackedMask(Toon)ColorR2
* **G <= 0.49**: PackedMask(Toon)ColorG1
* **G >= 0.51**: PackedMask(Toon)ColorG2
* **B <= 0.49**: PackedMask(Toon)ColorB1
* **B >= 0.51**: PackedMask(Toon)ColorB2

### High0/High1/High2
Eye highlight textures. Pretty self-explanatory. Although the vanilla Umamusume textures render the highlights white, only the red channel is actually used. High2 is unused, so you can leave it empty.

![](https://i.imgur.com/j65QoPO.png)

### ZekkenNumberTex
The racing bib's number texture. Pretty self-explanatory. You probably won't be using this.

![](https://i.imgur.com/ozsEpCK.png)

## Parameter Descriptions-
### PackedSpecularColor/PackedMaskColor/PackedMaskToonColor
RGB color values packed into a single float32. MGSV's shaders only give you 32 float parameters to work with. To store an RGB color normally, you're using 3 of those limited 32 floats.

These shaders need 12 separate colors just for the mask colors alone. Stored normally, that would be 36 floats; four more than we're even able to store!

So what was my solution? Make use of an algorithm to pack these RGB values into a single float value, which we can accurately recover the original RGB values from! This means we can store our 12 colors in 12 floats instead of 36!

I wrote a packer on my GitHub site which you can use to calculate these color values.

[You can find it here!](https://bobdoleowndu.github.io/mgsv/packedcolors/)

For example, #FF00FF gets packed to 1.9922178983688354. The shader then takes this packed value and unpacks it back to the original #FF00FF value, which it then makes use of.

### Cutoff
The cutoff value the TripleMaskMap's blue channel compares against when deciding if a pixel should be discarded or not.

### HeadBoneGroupIdx
The index for the head bone within its bone group. You can generally find this in Blender by looking at the main face mesh using the material instance, and checking its vertex groups. I.e. if the vertex group is SKL_003_NECK, SKL_004_HEAD, the head bone's index is 1 within the group.

![](https://i.imgur.com/LymDH15.png)

## Usage
### Setting Up the Model
First, the model needs to be set up correctly for the shaders. You will need a copy of every mesh, which will have a deferred shader attached to it. Why is this necessary? These toon shaders are forward shaders, and do not write to the depth-buffer. This creates issues with motion blur, depth of field, and with certain effects drawing on top of the meshes. Having a deferred shader mesh alongside the forward shader mesh forces the depth write and solves all of these issues. You will also need a another copy of each mesh you want to use the outline shader on with flipped normals. Flipping the normals allows us to keep the outline mesh hidden and extrude it backwards to draw the outline.

If you're using Blender, I've written a script which automatically creates these mesh copies (UmaMeshDuper.py), including flipping the normals on the outline mesh. Once you've finished editing your model, select the root of the model in object mode, go to the scripting tab and open the script, then simply run it.

## Fmdl Studio
You'll want to place the FoxShadersCustom folder inside the Fmdl Studio/Shaders folder. These Unity shaders will allow you to set up your model for the real shaders in MGSV.

To set up a given mesh, first use Fmdl Studio > Edit Material Presets. Using any preset, enter what you want the material's name to be in Rename Material, then apply the preset to the mesh. You can then drag the desired Diamond Uma shader file from the FoxShadersCustom folder within Unity onto the material on the right-side panel to apply it. If you want, you can then create a new material preset in the Material Preset Editor for the shader and then press Save.

From there, you'll need to set up the parameters as described above, and apply the textures.

### Applying the Textures
You likely won't have all of the textures Umamusume uses on your model. (Most Umamusume models don't even use all of the available textures.) So it's important to know what to put in their place.

If you're missing any of the following:
* **TripleMaskMap**: Use cm_flat_metallic_srm. It's a texture with both the R and B channels set to 1.0. So your model won't default to the ToonMap, and it won't have any parts being discarded by the cutoff.
* **OptionMaskMap**: Use cm_flat_black. Note: using cm_flat_black will disable both rim lighting, and the simulated EnvMap reflection.
* **EnvMap**: Use cm_flat_black for no reflection, or you can use the default Umamusume EnvMap texture.
* **EmissiveTex**: Use cm_flat_black.
* **MaskColorTex**: Use cm_flat_gry128. The mask color function has a gap at 0.5 RGB where the mask colors aren't applied. So if you're not dynamically applying colors to your diffuse/toon textures, cm_flat_gry128 will preserve your texture colors.
* **ToonMap**: Either reuse your diffuse texture, or create a darkened copy of it. (Multiplying it by #9B9B9B is what Umamusume does for the racing bibs, and should give a decent result.)

### Eyes
If you're using the eye shader, it expects the texture to be formatted so one set of the eye texture takes up 1/4 of the texture's width. So if your eye texture is just a single iris, creating a copy of it consisting of the iris placed four times horizontally should work. See below for how Umamusume formats its eye textures. Umamusume's eye textures have four horizontal sets of irises, with the top row being for the left eye and the bottom for the right eye.

![](https://i.imgur.com/eYr495a.png)

The highlight textures are simple. Just a black texture the same size as a single iris segment of the eye texture (128 x 128 using the 512 x 256 example above), colored white where the highlights will appear. If you don't have a highlight texture, use cm_flat_black.

### Outlines and Deferred Shader Meshes
All outline meshes will use diauma_toon_outline, and just receive the Diffuse and TripleMaskMap textures. Use the same ones that are applied to your normal meshes. Certain meshes generally do not use outlines, such as a character's eyes, so you can delete the outline meshes you don't want/need if you're using the Blender script to automatically create them. The deferred shader meshes should have a simple deferred shader applied to them such as fox3DDF_blin_LNM. You do not need to apply textures to these meshes, as they won't be visible. If you are using the TripleMaskMap's cutoff feature, instead of fox3DDF_blin_LNM, use diauma_3ddf_blin. Feed it the TripleMaskMap and set the cutoff value, and it will discard the unwanted pixels.

### Setting Up the FoxMesh Components
You'll want to put all three mesh types in the mesh group for their part. I.e. an arm mesh, its deferred mesh, and its outline mesh all go into MESH_arm. For both the normal mesh, and the outline mesh, you'll want to check the *Blend*, *No Shadow* and *Forward* mesh flags. The shaders won't work unless you check Blend and Forward. You can leave No Shadow unchecked on your normal meshes and check it on the deferred meshes instead; but I prefer to just leave everything unchecked on the deferred mesh to keep it simple.

### Finishing Up
Outside of that, the Fmdl Studio process is no different than usual. Set up the model and export it.

## In Game
Make sure you install the Diamond Uma .mgsv, and you've exported all of your textures to .ftex(s). With that done, you should be good to go!

## Special Thanks
* ClearEdge for mgsv fsop tool, which this would not have been possible to make without.
* Joey for help with how forward shaders and the mesh flags work.
* Tex and caplag for Infinite Heaven, which makes this much less painful to install.
* choom raider for Diamond Mod Manager which made testing changes much faster than it otherwise would've been.