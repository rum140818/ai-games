# 餐厅游戏引擎评估：Phaser vs PixiJS（微信小游戏包体）

日期：2026-12-28。现状：v6 单文件 Canvas 2D，457,734 字节（素材 base64 约 313KB 原始量、代码约 37KB）。

## 结论
**选 PixiJS（6.x/7.x + weapp-adapter + @pixi/unsafe-eval），不选 Phaser。**
包体两者都装得下，决定因素是微信适配难度和我们已有代码的复用率，不是大小。
暂不直接迁移 v6：引擎解决不了画风/走路/遮挡（那些是素材和逻辑问题，v6 已修），
迁移是为微信上架做准备，应在独立分支做 POC 验证后再切，避免把刚修好的版本推倒。

## 包体账（微信主包 ≤4MB、主包+分包 ≤30MB，官方口径）
| 方案 | 引擎原始体积 | +现有素材0.31MB+代码0.04MB | 主包余量 |
|---|---|---|---|
| 现状 Canvas | 0 | 约0.46MB | 约3.5MB |
| PixiJS 全量 min | 约0.91MB（gzip约249KB） | 约1.26MB | 约2.7MB |
| PixiJS 按需打包(sprite/text) | 约0.55MB（gzip约166KB） | 约0.90MB | 约3.1MB |
| Phaser 4 min | 约1.38MB（gzip约344KB），不可 tree-shake | 约1.73MB | 约2.3MB |

注：微信按代码包文件计，gzip 数字只作下载参考；即使用原始体积算，两者都远低于 4MB。
真正吃包体的是后续素材（更多人物/菜品/场景），余量要留给素材和分包，不是引擎。

## 为什么 PixiJS 更适合我们
1. 我们已有完整逻辑层：客流模型、寻路、骨骼 FK 角度、遮挡排序、经营数值。
   PixiJS 是渲染器，只换绘制层（Sprite+锚点=骨骼分件、Container zIndex=深度排序、
   Texture 裁剪=桌面/椅背遮挡片、Graphics/ParticleContainer=粒子），逻辑原样保留。
2. Phaser 是全框架（场景/物理/音频/瓦片地图），我们用不上物理和瓦片，
   迁移等于按它的 Scene/Input/Tween 重写一遍，现有骨骼和遮挡技巧要重新适配，风险大。
3. 微信环境无 DOM/BOM、禁 eval/new Function、WebGL 只支持 GLSL 100：
   - PixiJS 有成熟路径：weapp-adapter 模拟 DOM + @pixi/unsafe-eval 替换 shader 编译；
     选 6.x/7.x 避开 7+ 部分 shader 升 GLSL 300 的坑（社区实测），不用 v8（WebGPU 微信不支持）。
   - Phaser 依赖 DOM 更重（Scale Manager、DOM 元素、音频解锁），适配案例少、坑未知。

## 迁移清单（POC 分支，逐项验证再切主线）
1. 构建：Vite/Rollup 输出 CJS 单文件（微信不支持 ESM/动态 import），PixiJS 按需引入。
2. 适配层：weapp-adapter 第一行引入；canvas 用 wx.createCanvas 全局对象；入口延迟两帧再访问 wx。
3. 渲染层替换：场景图 Sprite、人物分件 Sprite 设 pivot、桌面/椅背用同一纹理裁剪区域做前景片，
   按 y 设 zIndex 排序（对应 v6 drawables 逻辑，一一映射）。
4. UI：现有 DOM 页签/按钮微信里不存在，改 Pixi Container+Text 重做（这是最大工作量，与引擎选择无关）。
5. 音频：WebAudio 合成 BGM 改 wx.createInnerAudioContext 预渲染音频文件，或保留合成逻辑走 wx WebAudio。
6. 存储/触摸：localStorage→wx.setStorageSync；触摸事件走 adapter 的 TouchEvent 补丁。
7. 素材：base64 内嵌改独立文件进分包/CDN，首包只留首屏场景+人物。

## 风险与未验证
- 未在微信开发者工具实测 PixiJS 6/7 + adapter 的启动和帧率，POC 前不能承诺。
- 真机帧率/发热、GLSL 兼容、unsafe-eval 在新基础库的表现都要实测。
- 引擎不提升画风：人物精致度仍取决于生图素材，骨骼自然度仍取决于角度调参。

来源：微信包体口径见官方分包文档转述（主包4MB/总30MB）；引擎体积为 2026 年社区实测
（Phaser 4.2.1 min 1,375,976B/gzip 352,455B；PixiJS 8.23 min 912,519B/gzip 255,277B；
PixiJS 按需 sprite+text 553KB/gzip 166KB）；微信适配坑见掘金 PixiJS 小游戏实测文。

## 迁移落地（2026-12-28 v7）
已按上选型完成 PixiJS 7.4.2 渲染层迁移并上线 ?v=7：Pixi 内嵌单文件（456KB MIT），
总包 916,026 字节。世界容器=相机变换，Sprite分件=骨骼、zIndex=遮挡排序、
Texture裁剪=桌面/椅背前景片、Graphics=粒子/骨骼线/气泡框、Text=招牌/气泡/飘字；
逻辑/客流/寻路/FK骨骼角度零改动，存档迁 restaurant_v7 兼容旧档。
CDP真机尺寸验证：renderer=WebGL、客人走正门入座、气泡/粒子/骨骼线正常。
未做：微信 weapp-adapter+unsafe-eval 适配、DOM UI 改 Canvas、真机帧率发热。
