Uniforms 是传递给核心着色器的变量，帮助决定着色器的行为。

### GameTime
`GameTime` 在核心着色器中无限增加。它似乎与服务器同步，因此在不同玩家之间也是一致的。通过让服务器出现延迟可以观察到这一点。据观察，`fract(GameTime * 1200)` 大约每秒循环一次。

### Fog
#### FogColor
`FogColor` 决定了通常在渲染距离边缘或岩浆下方显示的雾霾颜色。`FogColor` 的 alpha 值决定了雾霾的密度。
#### FogStart
`FogStart` 决定了雾霾的开始位置（假设以方块为单位）。据观察， `FogStart`  值越低，屏幕会越倾向于显示 `FogColor` 的颜色.
#### FogEnd
`FogEnd` 决定了雾霾的结束位置。

### Position
#### 对于方块着色器
`Position` 是一个向量，表示相对于世界空间中西南角（需要确认）的 xyz 坐标。
#### 对于实体着色器
`Position` 是一个向量，表示相对于摄像机空间（即相对于摄像机）的 xyz 坐标。实质上，实体的 `Position` 就是 `Position + ChunkOffset`，但坐标系统不同。

### ChunkOffset
一个向量，表示每个区块相对于玩家的 xyz 坐标。因此，同一区块中的所有方块具有相同的 `ChunkOffset`. `ChunkOffset` 是在世界空间中的（需要确认）。

### ScreenSize
一个向量，表示屏幕的尺寸。如果 Minecraft 的分辨率为 1920x1080，则 `ScreenSize` 为 `vec2(1920.0, 1080.0)`。

### Light0_Direction
这个 uniform 似乎用于阴影处理。已观察到它在旋转时始终指向相同的方向。

### Light1_Direction
这个 uniform 似乎用于阴影处理。已观察到它在旋转时始终指向相同的方向。
