Core shaders are at the heart of the shader system, controlling most of the rendering in the game. If you want to do anything other than post-processing, this is where you want to look.

# Non-rendertype Shaders
There are a good amount of shaders that are not prefixed with `rendertype_`. These have a pattern of being for more general purposes, like rendering the entire sky, all particles, or many GUI elements.

### blit_screen
Blit copies one buffer to another, but this shader cannot be edited with resource packs.

### particle
Renders all particles. For some particles, the alpha value specified in the shader will override the particle’s inbuilt transparency e.g. in the sneeze particle. Others, like the splash particle, don't seem to allow this. More testing needed.

### position
Determines the color of the sky.

### position_color
Handles a few different things:
* The black transparent background on UI elements such as the chat field or the pause menu,
* The Mojang loading background,
* Highlighting item slots,
* The background of tooltips,
* The transparent lower hemisphere overlay on the sky approximately between times 11315 to 14150 (sunset) and 21830 to 24670 (sunrise),
* The black bars on the sides when scoped in with a spyglass.

For UI elements, Position is the screen size divided by the GUI scale. E.g. 1920x1080 with GUI scale 3 means Position for x will be [0,640] and for y [0,360].

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_color.png)

### position_tex
Handles a few different things:
* The Sun and Moon,
* The worldborder, 
* Most GUI textures (like the hotbar, buttons), 
* Overlays (pumpkin blur, powder snow, the vignette),
* The crosshair.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex.png)

### position_tex_color_normal
Clouds.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex_color_normal.png)

### position_color_tex
The fire overlay when the player is burning.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_color_tex.png)

### position_tex_color
Handles three things: the End sky, the main menu panorama, and menu backgrounds.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex_color.png)

# Rendertype Shaders
These shaders tend to be more specific with their purpose. For each shader name here, assume it is prefixed with `rendertype_`.

## Blocks

### solid
All solid blocks, lava, opaque falling blocks, and leaves in fast mode.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_solid.png)

### cutout
All non-cube-hitbox blocks. Check [here](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) for a mostly comprehensive list.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_cutout.png)

### cutout_mipped
Some tinted blocks and some non-full solid blocks. Check [here](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) for a mostly comprehensive list.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_cutout_mipped.png)

### translucent
Translucent blocks like water and stained glass. Check [here](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) for a mostly comprehensive list.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_translucent.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_translucent_2.png)

### tripwire
The middle section(s) of a tripwire.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_tripwire.png)

### crumbling
The cracks when mining a block. Has some in-built transparency.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_crumbling.png)

### beacon_beam
The beam of a beacon. Seems to get rendered behind clouds.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_beacon_beam.png)

### end_portal
The strange image in the end portal.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_end_portal.png)

### end_gateway
The strange image in the end gateway. Uses the same vertex and fragment shaders as `end_portal` by default.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_end_gateway.png)

## Entities

### entity_cutout_no_cull
All entities, guardian beams, and shulker boxes (both placed and in inventory).

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_2.png)

### entity_translucent
Translucent entities and parts of entities: slimes, players, markings on horses, shulker bullets, elder guardian particle effect. 

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_2.png)

### entity_solid
Handles a few different things: 
* The base (not flag) of banners,
* Shulker heads, 
* Books on lecterns/enchantment tables, 
* Shields, 
* Beds, 
* The bell part of bells, 
* Capes, 
* Shells of conduits, 
* Paintings, 
* Tridents, 
* The ears on the Deadmau5 skin,
* The bottom skin layer of the first-person hand,
* The conduit item in the inventory.

With item frames, the item frame entity itself is part of the shader, however, items on it are not. Only the filled-in parts of maps placed on an item frame are part of the shader.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid_2.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid_3.png)

### entity_translucent_cull
Flat texture items held by entities and in the inventory. Also affects translucent items in non-Fabulous mode, but does not affect normal glass or glass panes. Only applies in non-Fabulous mode. If Fabulous is on, see `item_entity_translucent_cull`.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_cull.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_cull_2.png)

### armor_cutout_no_cull
Armour on entities.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_armor_cutout_no_cull.png)

### armor_entity_glint
The glint on enchanted armor. Has some in-built transparency.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_armor_entity_glint.png)

### energy_swirl
Charged creeper (and possibly Wither, needs testing) swirling outline.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_energy_swirl.png)

### eyes
The entire body of an entity that has glowing eyes (not the eyes themselves). Has some in-built transparency.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_eyes.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_eyes_2.png)

### leash
Leads.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_leash.png)

### entity_shadow
The blocks that are affected by an entity’s shadow, but not the shadow itself. This is locked to the block grid.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_shadow.png)

### entity_cutout_no_cull_z_offset
Skulls on entities and as an item. Also renders Shulker shells.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_z_offset.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_z_offset_2.png)

### entity_cutout
Block items in the inventory or hand/head of an entity. Does not include Shulker boxes (see `entity_cutout_no_cull
`), but does include chests in minecarts.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout.png)

### entity_decal
Colors the Ender Dragon while it’s dying.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_decal.png)

### item_entity_translucent_cull
Dropped items that are translucent, only used in Fabulous mode.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_item_entity_translucent_cull.png)

### entity_smooth_cutout
End crystal beams.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_smooth_cutout.png)

### entity_no_outline
The color and pattern of banners.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_no_outline.png)

### entity_alpha
Used in the death animation of the dragon. Seemingly only affects the dragon’s wings, possibly messed with in code?

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_alpha.png)

### water_mask
Hides the water in a boat. Changing the color doesn't have an effect, but changing the position does.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_water_mask.png)

### outline
Glowing effect on entities. This buffer only draws the already-outlined and semi-transparent glowing, not covering the entire entity like pre-1.17.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_outline.png)

## Misc
These `rendertype` shaders don't fit into either of the other categories, so they go here.

### lines
Handles a few different things:
* The outline when hovering over a block,
* The debug crosshair,
* The f3+B hitbox displays,
* The f3+G chunk border displays,
* Previews in the structure block.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_lines.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_lines_2.png)

### text
All parts of text, including the shadow. Handles _all_ text.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_text.png)

### text_see_through
The nameplates of players and entities with custom names.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_text_see_through.png)

# Unknown Shaders
These are shaders that exist in the files that we do not currently know the purpose of. More testing is needed for these. If you would like to help test these, try setting the FragColor or VertexColor to vec4(1.0, 0.0, 0.0, 1.0) in case you're able to find their use.

### block
Has 2 ins (`UV0` and `UV2`) and 2 outs (`texCoord0` and `texCoord2`), no math other than what’s included in most other shaders. Not observed ingame, may only be used as a base.

### new_entity
Has 3 ins (`UV0`, `UV1`, and `UV2`) and 3 outs (`texCoord0`, `texCoord1`, and `texCoord2`), no math other than what’s included in most other shaders. Not observed ingame, may only be used as a base.

### position_color_lightmap
Similar to `position_color`, but includes a second sampler for lightmap calculations. Not observed ingame.

### position_color_tex_lightmap
Similar to `position_color_tex`, but includes a second sampler for lightmap calculations. Not observed ingame.

### position_tex_lightmap_color
Similar to `position_tex_color`, but includes a second sampler for lightmap calculations. Not observed ingame.

### rendertype_armor_glint
Functionally the same as `rendertype_armor_entity_glint`. Not observed ingame, may only be used as a base.

### rendertype_text_intensity
Functionally the same as `rendertype_text`, except it uses the red value for every color in the texture calculation. Not observed ingame, may only be used for internal calculations. 

### rendertype_text_intensity_see_through
Functionally the same as `rendertype_text_see_through`, except it uses the red value for every color in the texture calculation. Not observed ingame, may only be used for internal calculations.