一些用于光照的工具。 [在此下载！](https://github.com/ShockMicro/Minecraft-Shaders/releases/tag/v1.0-light)

### 一切都使用 `minecraft_sample_lightmap()`
在原版 Minecraft 中，一些元素（如实体、标牌上的文字、粒子等）并未使用光照贴图函数来确定其实际光照，而是选择使用带有相同参数的 `texelFetch()`。此工具通过修改这一点，且默认不会影响原版渲染。

### 方块和天空光 Uniform 变量
向 `light.glsl` 添加了两个浮点变量，使得检查光照等级变得更加简单。