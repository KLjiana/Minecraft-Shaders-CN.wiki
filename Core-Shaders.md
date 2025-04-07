核心着色器是着色器系统的核心，控制着游戏中的大部分渲染。如果你想做除了后期处理以外的任何事情，这里就是你需要关注的地方。

# 非渲染类型着色器
有相当一部分着色器并未以 `rendertype_` 为前缀。这些着色器通常用于更通用的用途，比如渲染整个天空、所有粒子或许多 GUI 元素。

### blit_screen
Blit 将一个缓冲区复制到另一个缓冲区，但这个着色器无法通过资源包进行编辑。

### particle
渲染所有粒子。对于某些粒子，着色器中指定的 alpha 值会覆盖粒子自带的透明度，例如喷嚏粒子。其他粒子，如溅水粒子，似乎不允许这样做。还需要更多测试。

### position
决定天空的颜色。

### position_color
处理以下几种不同的情况：
* UI 元素（如聊天框或暂停菜单）上的黑色透明背景，
* Mojang 加载背景，
* 高亮显示物品栏槽位，
* 工具提示的背景，
* 天空上透明的下半球覆盖层，大致出现在 11315 到 14150（黄昏）和 21830 到 24670（黎明）之间，
* 使用望远镜时，屏幕两侧的黑条。

对于 UI 元素，`Position` 是屏幕尺寸除以 GUI 缩放比例。例如，1920x1080 的分辨率和 GUI 缩放比例为 3 时，`Position` 的 x 范围是 [0,640]，y 范围是 [0,360]。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_color.png)

### position_tex
处理以下几种情况：
* 太阳和月亮，
* 世界边界，
* 大部分 GUI 纹理（如热条、按钮），
* 覆盖层（南瓜模糊、粉雪、暗角效果），
* 十字准星。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex.png)

### position_tex_color_normal
云。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex_color_normal.png)

### position_color_tex
玩家燃烧时的火焰覆盖层。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_color_tex.png)

### position_tex_color
处理三种情况：末地的天空、主菜单全景图和菜单背景。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/position_tex_color.png)

# 渲染类型着色器
这些着色器通常具有更具体的用途。这里的每个着色器名称假设都以 `rendertype_` 为前缀。

## 方块

### solid
所有实心方块、岩浆、不透明的掉落方块和快速模式下的叶子。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_solid.png)

### cutout
所有非立方体碰撞框的方块。可以在 [这里](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) 查找一个大致完整的列表。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_cutout.png)

### cutout_mipped
一些有色方块和一些非完全实心的方块。可以在 [here](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) 查找一个大致完整的列表。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_cutout_mipped.png)

### translucent
半透明方块，如水和染色玻璃。可以在 [here](https://gist.github.com/boq/4514320b590de1fbe84349d23b542b28) 查找一个大致完整的列表。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_translucent.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_translucent_2.png)

### tripwire
绊线钩的中间部分。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_tripwire.png)

### crumbling
挖掘方块时的裂痕。具有一些内建透明度。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_crumbling.png)

### beacon_beam
信标的光束。似乎会在云层后面渲染。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_beacon_beam.png)

### end_portal
末地传送门中的奇怪图像。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_end_portal.png)

### end_gateway
末地传送门中的奇怪图像。默认使用与 `end_portal` 相同的顶点和片段着色器。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_end_gateway.png)

## 实体

### entity_cutout_no_cull
所有实体、远古守卫者的激光、潜影盒（放置和物品栏中）。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_2.png)

### entity_translucent
半透明的实体或实体部分：史莱姆、玩家、马的花纹、潜影弹、远古守卫者的粒子特效。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_2.png)

### entity_solid
处理以下内容：
* 旗帜的底座（不包括旗面），
* 潜影贝头部，
* 讲台/附魔台上的书，
* 盾牌，
* 床，
* 钟的铃铛部分，
* 披风， 
* 潮涌核心外壳，
* 画，
* 三叉戟，
* Deadmau5 皮肤的耳朵，
* 第一人称下手的第二层皮肤，
* 在背包中的潮涌核心物品。

对于物品展示框，展示框本体属于此着色器，但其上的物品不属于。展示框上的地图中被填充的区域属于此着色器。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid_2.png) ![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_solid_3.png)

### entity_translucent_cull
实体持有的贴图类物品及物品栏中展示的贴图物品。也会影响普通图形模式下的透明物品，但不影响普通玻璃或玻璃板。仅适用于非_极佳！_模式。如开启_极佳！_，请参见 `item_entity_translucent_cull`。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_cull.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_translucent_cull_2.png)

### armor_cutout_no_cull
实体上的护甲。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_armor_cutout_no_cull.png)

### armor_entity_glint
附魔护甲的附魔光泽效果。内置透明度。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_armor_entity_glint.png)

### energy_swirl
带电苦力怕（可能还有凋灵，待测试）的旋转轮廓。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_energy_swirl.png)

### eyes
拥有发光眼睛的实体——整个身体都用此着色器（不是只包括眼睛）。具有一些透明度。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_eyes.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_eyes_2.png)

### leash
拴绳。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_leash.png)

### entity_shadow
实体阴影影响到的方块，而不是阴影本身。锁定在方块网格上。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_shadow.png)

### entity_cutout_no_cull_z_offset
实体头骨与作为物品的头颅。也渲染潜影贝壳。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_z_offset.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout_no_cull_z_offset_2.png)

### entity_cutout
物品栏或实体手上/头上的方块类物品。不包括潜影盒（见 `entity_cutout_no_cull`），但包括矿车中的箱子等。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_cutout.png)

### entity_decal
末影龙死亡时染色的模型。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_decal.png)

### item_entity_translucent_cull
掉落物中的半透明物品，仅在_极佳！_模式下使用。
Dropped items that are translucent, only used in Fabulous mode.

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_item_entity_translucent_cull.png)

### entity_smooth_cutout
末地水晶的光束。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_smooth_cutout.png)

### entity_no_outline
旗帜的颜色和图案。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_no_outline.png)

### entity_alpha
初步渲染末影龙死亡动画中的末影龙模型。[详见](https://zh.minecraft.wiki/w/%E7%9D%80%E8%89%B2%E5%99%A8#entity_alpha)

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_entity_alpha.png)

### water_mask
隐藏船中的水。更改颜色无效，但可以通过更改位置来影响显示。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_water_mask.png)

### outline
实体发光效果。该缓冲区只渲染已标记为发光的半透明部分，不像 1.17 以前那样整实体发光。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_outline.png)

## 杂项
这些 `rendertype`_ 着色器不属于块或实体，因此单独分类。

### lines
处理以下内容：
* 指向方块时的边框高亮，
* 调试准星，
* F3+B 的碰撞箱显示，
* F3+G 的区块边界，
* 结构方块的预览显示。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_lines.png)
![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_lines_2.png)

### text
所有文本内容，包括其阴影。处理游戏中 _所有_ 文本的渲染。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_text.png)

### text_see_through
玩家与命名实体的名称标签。

![](https://github.com/ShockMicro/Minecraft-Shaders/blob/main/explanation_screenshots/rendertype_text_see_through.png)

# 未知着色器
这些着色器存在于游戏文件中，但我们目前尚不清楚它们的用途。需要更多测试。如果你愿意协助测试，可以尝试将 `FragColor` 或 `VertexColor` 设置为 vec4(1.0, 0.0, 0.0, 1.0)，看看能否找到它们的用途。

### block
有两个输入（`UV0` 和 `UV2`），两个输出（`texCoord0` 和 `texCoord2`），除了一些通用计算外没有其他数学操作，在游戏中并未使用。

### new_entity
有三个输入（`UV0`、`UV1` 和 `UV2`），三个输出（`texCoord0`、`texCoord1` 和 `texCoord2`），除了常规操作外无其他数学计算，在游戏中并未使用。

### position_color_lightmap
与 `position_color` 类似，但多了一个采样器用于光照贴图计算。在游戏中未被观察到。

### position_color_tex_lightmap
与 `position_color_tex` 类似，但多了一个采样器用于光照贴图计算。在游戏中未被观察到。

### position_tex_lightmap_color
与 `position_tex_color` 类似，但多了一个采样器用于光照贴图计算。在游戏中并未使用。

### rendertype_armor_glint
功能上与 `rendertype_armor_entity_glint` 相同。在游戏中并未使用。

### rendertype_text_intensity
功能上与 `rendertype_text` 相同，但在纹理颜色计算中只使用红色通道的值。在游戏中未被观察到，可能仅用于内部计算。

### rendertype_text_intensity_see_through
功能上与 `rendertype_text_see_through` 相同，但在纹理颜色计算中只使用红色通道的值。在游戏中未被观察到，可能仅用于内部计算。