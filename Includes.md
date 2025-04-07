Includes是特殊的核心着色器，包含了不同着色器之间共享的代码，所有这些文件都使用 `.glsl` 文件扩展名。本页将记录这些 `Includes` 及其用途。

### fog
包含两个函数：
* `linear_fog()`：根据传入的 `vertexDistance` 值为像素加上雾霾效果。
* `linear_fog_fade()`：计算一个像素应该有多么模糊，使用与 `linear_fog()` 类似的逻辑。

### light
包含两个函数：
* `minecraft_mix_light()`：控制实体和物品栏中物品的光照。似乎没有使用任何光照贴图数据，而是采用与 `minecraft_sample_lightmap()` 类似的计算方式，在实体着色器中进行处理。
* `minecraft_sample_lightmap()`：控制方块的光照。传入两个值：`lightMap` 和 `uv`。`lightMap` 是一个 `sampler2D`，包含所有光照贴图的颜色数据，而 `uv` 包含光照等级。`uv` 的 x 值是方块光照乘以 16，y 值是天空光照乘以 16。当 GUI 元素如文本或背包中的物品被修改以使用该函数时，似乎同时使用了最大光照值 15 的方块光照和天空光照。

### matrix
包含一个函数：`mat2_rotate_z()`，用于创建一个二维旋转矩阵。在片段着色器中用于终界传送门的图像。

### projection
包含一个函数：`projection_from_position()`，用于从某个位置投影图像。在顶点着色器中用于终界传送门的图像。