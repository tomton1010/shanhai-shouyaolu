# 道士与狌狌待机图

Tom 定稿的两张透明底待机图，接进招摇之山这一局，替换原来的色块。不要重绘、改色。以后做动作帧，用 `source/` 里的高清图，不要用游戏里缩过的那张。

灵宠是狌狌。

| 角色 | 原画朝向 | 画面边长 | 锚点 |
| --- | --- | --- | --- |
| 道士 | 略俯视，面朝右下。往左走时水平翻转 | 70px，身高约 64 | 躯干。袍摆不参与接触和拾取 |
| 狌狌 | 同样的镜头，面朝右下。往左走时水平翻转 | 70px，身高约 64 | 躯干。耳朵、毛发和手脚不参与接触和拾取 |

正上、正下约 20 度以内不翻面，避免贴着上下走时来回闪。同屏按最近邻缩放，不用线性过滤。

胸口符纸跟着冲刺冷却换贴图，不再用色块：能冲时是朱砂，冷却中是暗褐红，冲刺那一下是骨白、边是朱砂。显示仍是 6×10，相对躯干的偏移仍是 (4, -8)，原点在中心。纸面已经铺到贴图边缘，没有为透明边改锚点。往左走时只水平镜像这个偏移，和原来的色块一样。纸上没有字。同屏按最近邻缩放，不用线性过滤。冲刺的距离、时长和冷却没有改。

- 游戏读取：`public/art/player/taoist_idle.png`、`public/art/companion/xingxing_idle.png`（256×256，透明）。
- 胸口符纸：`public/art/player/talisman_ready.png`、`talisman_cooldown.png`、`talisman_dash.png`。
- 高清源图：`art/player/source/taoist_idle.png`（974×974）、`art/companion/source/xingxing_idle.png`（901×901）。符纸高清在 `art/player/source/talisman_ready.png`、`talisman_cooldown.png`、`talisman_dash.png`，三张并排的底图是 `talisman_states.jpg`。构建不会把源图打进页面。
