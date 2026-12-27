<img src="https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/icon.png" alt="LightShift" width="80" />

<a name="look-snapshot-bench调光快照台-使用手册"></a>

# LightShift 调光快照台 · 使用手册

Lighting Presets, A/B Compare & LUTs · velaturia · v1.0.0 · UE 5.8 / 5.9

[English](README.md) · [更新日志](CHANGELOG.md) · [反馈](https://github.com/velaturia/LookSnapshotBench-Docs/issues)

[启用插件](#enable) · [打开面板](#open) · [备份与导入](#backup) · [常见问题](#faq) · [恢复范围](#scope)

[下载完整图解（ZIP）](https://github.com/velaturia/LookSnapshotBench-Docs/archive/refs/heads/main.zip) · 解压后打开 [Guide.html](Guide.html)，即可离线查看全部步骤和原图。请保留同级的 assets 文件夹。

本手册从已安装 LightShift 的 Win64 编辑器开始。通过 Fab 安装时，引擎版本应与工程一致（5.8 或 5.9）。纯蓝图工程需要匹配的预编译版本。I1–I5 展示如何启用 LightShift。已启用可直接从 01 开始。

截图取自 UE 5.9。灰条遮住了本机路径和文件编号。示例文件 WarmCinema.cube 不随插件提供。

动手前，请先备份工程并保存当前关卡（Ctrl+S）。保存调光快照、拍摄场景版本、保存本关默认值、跨关批拍、备份及导入都需要已保存的关卡。临时参考只用于当下对照。快照记录灯光和机位，场景版本还保留原始 PNG 和布景记录。恢复无法找回已删除的物体或已覆盖的文件。

<a name="enable"></a>
<a name="1-安装与打开30-秒"></a>

## 0. 启用插件

**I1**　从关卡编辑器顶部点 **编辑**。下拉菜单底部有「插件」。

![I1 · 编辑](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI1_zh.png)

**I2**　点 **插件**。插件浏览器会打开，顶部有搜索框。

![I2 · 插件](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI2_zh.png)

**I3**　在搜索框输入 **LightShift**。结果中会出现日月图标和发布者 velaturia。

![I3 · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI3_zh.png)

**I4**　勾选 **LightShift** 图标左边的方框。窗口底部会提示重启。如果已经勾选，请直接跳到 01。

![I4 · LightShift](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI4_zh.png)

**I5**　保存好手头的工作后，点 **立即重启**。编辑器重新打开后，顶部工具栏会出现插件入口。

![I5 · 立即重启](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/stepI5_zh.png)

<a name="open"></a>
<a name="2-2-分钟快速上手"></a>

## 1. 打开面板，检查关卡

**01**　在关卡编辑器的工具栏点 **调光快照台**。面板里有「调光台」和「对照台」。停靠页签是「LightShift 调光快照台」，窄窗口可能缩短显示。能看到面板就跳到 02。

![01 · 调光快照台](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01_zh.png)

**01a**　如果工具栏看不到入口，点顶部的 **窗口**。菜单里会列出插件面板。

![01a · 窗口](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01a_zh.png)

**01b**　点 **LightShift 调光快照台**。这会打开和工具栏相同的面板。

![01b · LightShift 调光快照台](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step01b_zh.png)

**02**　点面板右上角「场景检查」旁的 **…**。会展开工作区菜单。

![02 · 点面板右上角「场景检查」旁的 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step02_zh.png)

**03**　需要换语言时，点 **语言**。每点一次会在自动、English、中文之间轮换。自动跟随编辑器。

![03 · 语言](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step03_zh.png)

**04**　点 **场景检查**。列表会显示已加载区域内的太阳光、天光、大气、雾和后期体积等。未加载区域里可能已有这些物体。

![04 · 场景检查](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step04_zh.png)

**04a**　只勾选确实需要补的对象。示例关卡缺四项，勾选后下方按钮亮起。若已齐全，请跳到 06。

![04a · 只勾选确实需要补的对象](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step04a_zh.png)

**05**　点 **补齐勾选项**。插件会在当前关卡添加勾选的对象，整组可用 Ctrl+Z 撤销。

![05 · 补齐勾选项](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step05_zh.png)

<a name="4-四套常用实战工作流"></a>

## 2. 试一套灯光

**06**　点顶部 **调光台（Look）**。下方会显示四个标签。

![06 · 调光台（Look）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step06_zh.png)

**07**　点 **通用预设（Presets）**。会显示氛围卡片和翻页按钮。

![07 · 通用预设（Presets）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step07_zh.png)

**07a**　如果只看到一张预设卡，向左拖动右侧面板的左边缘，直到出现多列卡片。已经是多列可以跳到 08。

![07a · 如果只看到一张预设卡，向左拖动右侧面板的左边缘，直到出现多列卡片](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step07a_zh.png)

**08**　在宽面板第 1 页点 **▶** 翻到第 2 页，找到「落日雾（Sunset Haze）」。窄面板只显示一张卡时，箭头会逐张切换。

![08 · ▶](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step08_zh.png)

**09**　双击 **落日雾（Sunset Haze）**。视口会变成暖色，已套用的卡片出现小勾。默认单击只选中。

![09 · 落日雾（Sunset Haze）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step09_zh.png)

**10**　拖动 **预设强度（Preset strength）**。画面会在 0% 到 100% 之间混合。松开生效，拖动中按 Esc 可取消。图中的「暖金远雾」是「落日雾」的来源名称，继续用当前预设即可。

![10 · 预设强度（Preset strength）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step10_zh.png)

**11**　等曝光稳定后点 **自动校准（Auto-fit）**。插件会按当前画面调整。重新套用会按当前强度重置校准和微调。

![11 · 自动校准（Auto-fit）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step11_zh.png)

**12**　按住 **按住看校准前（Hold before）** 查看之前的光照。松手返回。下次编辑前还可以撤销校准。

![12 · 按住看校准前（Hold before）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step12_zh.png)

**13**　展开 **测量与微调（Measurements & fine-tuning）**。能看到 16 桶直方图和截断读数。预设强度不足 100% 时，混合校准的读数是估算值。

![13 · 测量与微调（Measurements & fine-tuning）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step13_zh.png)

<a name="工作流-a同机位对比两套灯光"></a>

## 3. 对比落日和雨夜

**14**　落日生效时点底部 **设为参考**。按钮会变成「按住看参考」。如果已有参考，底部对比菜单里的「更新参考」可以替换它。

![14 · 设为参考](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step14_zh.png)

**15**　在宽面板预设区再点一次 **▶**。第三页会出现「雨夜」。

![15 · ▶](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step15_zh.png)

**16**　双击 **雨夜（Rainy Night）**。当前灯光变成雨夜，参考里仍保留落日。

![16 · 雨夜（Rainy Night）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step16_zh.png)

**17**　点底部「分屏」旁的 **…**。对比菜单里会出现「分屏左侧」。

![17 · 点底部「分屏」旁的 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step17_zh.png)

**18**　在「分屏左侧」选 **参考**。左侧将用刚存的落日。图里显示的是切换前的菜单。

![18 · 参考](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step18_zh.png)

**19**　点 **分屏（Split）**。视口中会出现一条竖向分界线。

![19 · 分屏（Split）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step19_zh.png)

**20**　左右拖动白色把手。左边看参考，右边看当前灯光。

![20 · 左右拖动白色把手](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step20_zh.png)

**21**　点视口上方 **退出分屏（Exit Split）**。当前画面会重新占满视口。

![21 · 退出分屏（Exit Split）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step21_zh.png)

<a name="工作流-b用多个机位校准同一套灯光"></a>

## 4. 保存方案，多机位精校

**22**　在「调光台」点 **调光快照（Snapshots）**。会看到名称栏和已存方案。

![22 · 调光快照（Snapshots）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step22_zh.png)

**23**　在名称栏输入便于辨认的名字，例如「雨夜方案 01」。下一条快照会用这个名字。

![23 · 在名称栏输入便于辨认的名字，例如「雨夜方案 01」](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step23_zh.png)

**24**　在已保存的关卡点 **存当前方案**。快照会记录本关灯光和机位。新关卡首次保存前按钮不可用，可先按 Ctrl+S。

![24 · 存当前方案](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step24_zh.png)

**24a**　核对列表里的新快照名称。想让精校覆盖更多角度，可以在其他机位重复 23–24。

![24a · 核对列表里的新快照名称](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step24a_zh.png)

**25**　点回 **通用预设**。当前预设下方是校准按钮。

![25 · 通用预设](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step25_zh.png)

**26**　点 **多机位精校（Multi-view）**。插件会评估当前机位和最近最多 5 个不同的快照机位，合计最多 6 个。已存快照不会被覆盖。图中的「胶片雨夜」是「雨夜」的来源名称。

![26 · 多机位精校（Multi-view）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step26_zh.png)

**27**　需要手调时点 **微调（Tune）**。面板会显示灯光、雾和曝光等滑块。

![27 · 微调（Tune）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step27_zh.png)

**28**　拖动 **空气薄雾浓淡（Fog Density）**。视口里的雾会随之变化，松开生效。

![28 · 空气薄雾浓淡（Fog Density）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step28_zh.png)

<a name="工作流-c保留现有灯光只叠加胶片风格或自己的-cube-lut"></a>

## 5. 试色与导入 LUT

**29**　在「调光台」点 **风格调色（Color）**。会看到胶片卡片和当前后期体积。

![29 · 风格调色（Color）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step29_zh.png)

**30**　把鼠标停在 **空气感（Airy）** 上。视口会临时试色，移开就恢复。

![30 · 空气感（Airy）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step30_zh.png)

**31**　点 **空气感** 正式套用。给关卡套用胶片 LUT 会生成或复用纹理资产。

![31 · 空气感](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step31_zh.png)

**32**　拖动 **调色强度（LUT strength）**。调色浓度会独立变化，不影响灯光预设强度。

![32 · 调色强度（LUT strength）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step32_zh.png)

**33**　检查 **锁定调色** 是否亮起。已亮就不用再点。切换灯光时会保留当前调色和强度。若出现冲突提示，「保留锁定调色」会沿用当前调色。

![33 · 锁定调色](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step33_zh.png)

**34**　想用自己的 LUT，点 **导入 .cube**。文件选择框会打开。没有自己的文件可以跳到 35。

![34 · 导入 .cube](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34_zh.png)

**34a**　选择一个 SDR 3D **.cube** 文件。示例使用 WarmCinema.cube，文件名会显示在下方。

![34a · .cube](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34a_zh.png)

**34b**　点 **打开**。导入成功后，调色区会新增一张以文件名命名的卡片。仅导入不会改变画面。

![34b · 打开](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34b_zh.png)

**34c**　点新出现的 **WarmCinema** 卡片。它会取代原来的调色。正式套用会在工程中创建或复用 LUT 纹理。

![34c · WarmCinema](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34c_zh.png)

**34d**　核对新卡片的青色选中框。示例中 **WarmCinema** 已取代「空气感」，左边的视口显示套用结果。

![34d · WarmCinema](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step34d_zh.png)

<a name="工作流-d锁定机位拍版本ab-拉帘审片与导出总览图"></a>

## 6. 拍摄、拉帘与导出

**35**　点顶部 **对照台（Compare）**。面板会切换到机位和图库工具。

![35 · 对照台（Compare）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step35_zh.png)

**36**　点 **单关对照（Viewport）**。会看到当前关卡的图库。

![36 · 单关对照（Viewport）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step36_zh.png)

**37**　在已保存的关卡点 **+ 拍一张**。新卡片保留原图、机位和已记录的场景状态。新关卡首次保存前该按钮不可用，可先按 Ctrl+S。

![37 · + 拍一张](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step37_zh.png)

**38**　改过灯光或布景后，保持原机位再点 **+ 拍一张**。示例里左边的方块被移高，图库中出现了 V1 和 V2。

![38 · + 拍一张](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step38_zh.png)

**39**　点「叠影（Ghost）」旁边图库工具栏的 **…**。这里管理整组图片，卡片上的「…」只管那一版。

![39 · 点「叠影（Ghost）」旁边图库工具栏的 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step39_zh.png)

**40**　选 **两张拉帘对比**。A/B 拉帘页签会显示两张拍摄时的原图。

![40 · 两张拉帘对比](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step40_zh.png)

**41**　拖动中间的白色把手。可以比较两版画面的同一处细节，左 A、右 B 标明各自版本。

![41 · 拖动中间的白色把手](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step41_zh.png)

**41a**　看完后点 **A/B 拉帘对照** 页签上的 ×。原来的对照台和版本卡仍在。

![41a · A/B 拉帘对照](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step41a_zh.png)

**42**　回到对照台，再点图库工具栏的 **…**。拉帘命令下方就是导出项。

![42 · 回到对照台，再点图库工具栏的 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step42_zh.png)

**43**　点 **导出总览图（Export Contact Sheet）**。插件会把图库里的版本排成一张带标签的 PNG。

![43 · 导出总览图（Export Contact Sheet）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step43_zh.png)

## 7. 预览恢复范围

**44**　在版本卡上点 **恢复布景（Restore Set Dressing）**。会先预览并列出本次影响范围。

![44 · 恢复布景（Restore Set Dressing）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step44_zh.png)

**45**　如果有跳过项，展开 **查看详情**。示例里有两个物体未匹配。已删除的物体无法靠恢复布景找回。

![45 · 查看详情](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step45_zh.png)

**46**　这次示范点 **取消（Cancel）**。预览会关闭，保留当前编辑。右侧蓝色确认按钮会应用已记录的范围。

![46 · 取消（Cancel）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step46_zh.png)

**47**　点 **调光台** 回到灯光工具。底部会显示对比操作条。

![47 · 调光台](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step47_zh.png)

**48**　点「分屏」旁的 **…**。菜单里有恢复原貌和恢复参考效果两项。

![48 · 点「分屏」旁的 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step48_zh.png)

**49**　点 **恢复原貌（Restore Original）**。预览会按当前机位显示进入关卡时记录的灯光。

![49 · 恢复原貌（Restore Original）](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step49_zh.png)

**50**　如果想保留新增灯光，请取消勾选 **同时关闭新增的局部光源**。预览会更新。图中仍然勾选，表示恢复时会关掉三盏新灯，但保留灯本身。

![50 · 同时关闭新增的局部光源](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step50_zh.png)

**51**　仅在预览符合预期时点 **恢复原貌**。相机不动，光照回到进入关卡时的状态。图中勾选了关灯。想保留所有修改就点取消。

![51 · 恢复原貌](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step51_zh.png)

<a name="backup"></a>

## 8. 备份与导入

**52**　在来源工程打开已保存的关卡，点面板右上角 **…**。工作区菜单会列出备份工具。未保存过的关卡请先按 Ctrl+S。

![52 · 在来源工程打开已保存的关卡，点面板右上角 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step52_zh.png)

**53**　点 **备份当前关卡方案**。系统会让你选择备份的存放位置。

![53 · 备份当前关卡方案](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53_zh.png)

**53a**　选一个可写目录。请放在 `<项目>/Saved/LookSnapshotBench/` 外面。示例用 **Backups**。

![53a · Backups](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53a_zh.png)

**53b**　点 **选择文件夹**。插件会在这里创建一个独立的 `LookBackup_<关卡>_<编号>` 子目录。

![53b · 选择文件夹](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53b_zh.png)

**53c**　记下完成提示中的 **LookBackup_…** 路径。这个子目录包含 `LookBackup.json`。转移时请保留整个文件夹。

![53c · LookBackup_…](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53c_zh.png)

**53d**　点 **关闭**，回到调光台。备份已经保存在刚才的目录里。

![53d · 关闭](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53d_zh.png)

**53e**　核对备份子目录里有 **LookBackup.json**。Windows 隐藏扩展名时只显示 LookBackup。图中还包含图库 Compare 和快照 Snapshots。

![53e · LookBackup.json](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step53e_zh.png)

**54**　在目标工程已保存的目标关卡中，点面板右上角 **…**。新建关卡需要先保存一次（Ctrl+S）。

![54 · 在目标工程已保存的目标关卡中，点面板右上角 …](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step54_zh.png)

**55**　点 **预览并导入备份**。系统会让你指定要读取的文件夹。

![55 · 预览并导入备份](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55_zh.png)

**55a**　选中直接含有 `LookBackup.json` 的 **LookBackup_…** 子目录。选到上一级 Backups 时，插件找不到清单。

![55a · LookBackup_…](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55a_zh.png)

**55b**　点 **选择文件夹**。插件会核对哈希、外部资产和冲突。校验后相同的文件会跳过，缺少外部资产或遇到冲突会中止。根据提示只看 55c、55d、55e 中对应的一项。

![55b · 选择文件夹](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55b_zh.png)

**55c**　**同路径**时，核对预览后点 **导入**。同一关卡中，校验通过且内容相同的文件会跳过，只补回缺失文件。图中有 3 项外部引用，跳过 5 个相同文件，只补回 1 份快照。蓝色按钮是取消。

![55c · 同路径](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55c_zh.png)

**55d**　**不同路径**时，核对原关卡和目标关卡的映射以及未匹配提示。确认无误才点 **重绑并导入**。图中两个物体未匹配，导入不会重建它们。分区关卡物体 GUID 不匹配时会中止。

![55d · 不同路径](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55d_zh.png)

**55e**　**如果提示冲突**，点 **关闭**。图中本地场景记录的曝光已改动，目标文件与备份内容不同。整次导入在写入前停止，已有文件不会被覆盖，缺失的快照也不会补回。请保留现有文件，先备份目标数据，再核对提示中的路径。

![55e · 如果提示冲突](https://cdn.jsdelivr.net/gh/velaturia/LookSnapshotBench-Docs@719e8c3a765778a59bca6f4b999e3fae802dab20/assets/step55e_zh.png)

备份包含本关快照、默认值、单关图库、共享机位和自定义预设。导出成片、临时参考与外部 UE 资产不在备份中。确认导入只会向 `<项目>/Saved/LookSnapshotBench/` 写入新增文件，不覆盖已有文件，也不直接修改打开的关卡。

<a name="scope"></a>
<a name="开始前先了解操作边界改什么存哪能恢复到哪"></a>
<a name="恢复原貌-回到进入关卡时的调光恢复参考效果-回到临时参考微调页的-恢复本关默认值-会应用已存参数清除本关自定义默认值-只清除默认值记录还原调色-恢复所选后期体积的原始-lut-设置图库的-恢复布景-还会应用已记录的物体变换编辑器显隐和材质覆盖"></a>

## 保存、撤销和恢复分别管什么

**临时参考**　只用来做当前对照。按住看原貌或按住反斜线键会临时显示进入关卡时的灯光。「恢复参考效果」预览临时参考。「还原调色」回到所选后期体积的原始 LUT。「恢复本关默认值」会应用保存的参数，「清除本关自定义默认值」只删除默认值记录。

**恢复原貌**　保留当前机位。可选的关灯范围为开始记录后新加且仍亮着的点光、聚光和矩形光源。灯的位置、强度和色温保留。后来加载的旧灯不算新灯。按住看原貌、重新拍摄分屏原貌、批拍原貌都按默认勾选时的效果显示。

**恢复布景**　可应用记录中的位置、旋转、缩放、编辑器临时显隐、支持的材质覆盖和灯光。拍摄范围内后来添加的物体会隐藏。隐藏关卡、未加载区块和未匹配的物体会跳过。已删除的物体无法重建。

**原图还是原地对比**　A/B 拉帘比较拍摄时的原始 PNG。原地对比在当前机位重绘支持的布景，改变视口大小后可重新对齐。地形雕刻、植被实例、蓝图子组件变换和任意蓝图变量不在恢复或重绘范围内。核对这些变化请看原图。

**撤销与文件**　Ctrl+Z 可撤销支持的灯光编辑和确认应用的布景改动。「另存为新版本」会保留旧版。覆盖会替换原图、机位和布景记录，删除会一起移除。Ctrl+Z 无法撤销这两类文件操作。完整工程需要单独备份。

<a name="可选的特征灯组"></a>

**其他入口**　快照行可单击套用、按住预览、设为参考、更新或删除。「同机位全拍并拉帘」可批量对照。「打开 A/B 对照」可重开最近一组。「跳机位」恢复拍摄时的视角和视野角度。「跨关批拍」支持记下当前机位或导入关卡相机。「放置特征灯」可替换、追加、锁定或撤销带标记的灯组，不接管其他灯。另注意：「将当前参数设为本关默认」、「重拍并覆盖…」和「跨关批拍」同样需要先保存当前关卡（`Ctrl+S`）。

<a name="3-界面标签与按钮速查"></a>

## 面板速查

| 位置 | 按钮 / 标签 | 作用说明 |
|---|---|---|
| 顶部切换 | **调光台（Look）** | 套用灯光氛围、悬停试胶片色/`.cube` LUT、手动微调与保存调光快照。 |
| 顶部切换 | **对照台（Compare）** | 管理锁定机位、拍摄场景版本、用 **A/B 拉帘** 对比原始截图并导出审片总览图。 |
| 调光台内 | **通用预设** | 13 套内置灯光氛围（按光色分 3 页）、**自动校准** 与 **多机位精校**。 |
| 调光台内 | **风格调色** | 7 套内置胶片风格（悬停即试色）、**导入 .cube**、**锁定调色** 开关与后期体积目标诊断栏。 |
| 调光台内 | **微调** | 手动微调曝光、色温、雾效和太阳/天光参数，支持单项和全部重置。 |
| 调光台内 | **调光快照** | 按关卡保存多个备选灯光方案；单击套用、按住预览，右侧支持 **设为参考 / 更新 / 删除**。 |
| 底部操作条 | **按住看原貌**（`\`） | 按住期间临时查看进入关卡时的灯光，松手弹回。 |
| 底部操作条 | **设为参考 / 按住看参考** | 临时保留一套调光供对照。以后还要用的方案请另存为调光快照。 |
| 底部操作条 | **分屏（Split）** | 在当前视口开启可拖动的实时分屏对比线。 |
| 底部操作条 | **`...`（对比选项）** | **更新参考**、**恢复参考效果**（带预览确认）、**恢复原貌**（带预览确认）、以及切换 **分屏左侧**（**原貌** 或 **参考**）。 |

<a name="5-内置氛围与快捷键速查"></a>

## 预设库和快捷键

### 13 套内置灯光氛围（按光色分 3 页）
| 页码 | 名称 | 英文名 | 氛围感觉 |
|---|---|---|---|
| **第 1 页** | **白展厅** | Clean Gallery | 干净中性的美术馆日光 |
| **第 1 页** | **晴天** | Sunny Day | 清透晴朗的户外日光 |
| **第 1 页** | **雪山晴** | Alpine Sun | 云海之上的清冽雪峰晨光 |
| **第 1 页** | **阴天雾** | Misty Overcast | 柔和低调的阴天薄雾 |
| **第 1 页** | **湖面雾** | Quiet Lake | 安静清冷的水岸蓝雾 |
| **第 1 页** | **海洞** | Sea Cave | 洞口透入的冰蓝清透天光 |
| **第 2 页** | **落日雾** | Sunset Haze | 暖金逆光的落日雾气 |
| **第 2 页** | **黄昏沙丘** | Dune Dusk | 暗青暮色配沙丘暖金高光 |
| **第 2 页** | **夜路雾灯** | Night Fog | 深蓝夜雾里的暖色光束 |
| **第 2 页** | **红雾** | Crimson Haze | 暗调绯红氛围光 |
| **第 3 页** | **雨夜** | Rainy Night | 湿润青绿夜灯雨夜 |
| **第 3 页** | **月下雪** | Moonlit Snow | 静谧朦胧的月夜雪景 |
| **第 3 页** | **蓝调雪夜** | Blue Hour | 暮色转夜的深靛蓝雪林 |

### 7 套内置胶片风格
`空气感` · `老胶片` · `暖复古` · `青橙调` · `北欧冷` · `淡彩` · `胶片黑白`

### 快捷键
- 打开面板后，按住反斜线键（`\`）可临时查看进入关卡时的灯光。
- 拖滑块时按 **`Esc`**：取消本次滑块拖动
- **`Ctrl+Z` / `Ctrl+Y`**：撤销 / 重做

<a name="faq"></a>
<a name="6-常见问题排查与卸载"></a>

## 排查和卸载

- **找不到 LightShift**　先核对安装版本是否与当前编辑器一致。I1–I5 展示插件管理器，01–01b 展示工具栏和窗口菜单入口。内部模块名仍是 `LookSnapshotBench`。
- **保存或拍摄按钮是灰色的**　新建关卡需要先保存一次（Ctrl+S），见 24 和 37。
- **能把方案带到其他工程吗？**　见 [52–55e](#backup)。相同文件会跳过，出现冲突会停止整次导入。请另做工程备份。
- **覆盖后能撤销吗？**　Ctrl+Z 找不回已覆盖或删除的拍摄文件。要保留两版，请用「另存为新版本」。详见[恢复范围](#scope)。
- **调色效果太弱**　核对目标后期体积、混合权重、边界和后续后期材质。即使选了胶片黑白，其他后期效果也可能让画面带色。
- **校准后偏亮或偏暗**　机位停稳后等约一秒，让曝光和间接光稳定再校准。
- **.cube 导入失败**　检查写入权限和文件。支持 SDR 显示空间 3D `.cube`，`LUT_3D_SIZE` 为 2 至 65，最大 32 MB。不支持纯 1D LUT，不做相机 Log 或 HDR 转换。
- **禁用或卸载插件**　「编辑 → 插件」里的 LightShift 开关在重启后生效。保留需要的本地数据和仍被后期体积引用的贴图。恢复原貌不会删除这些生成资产。移除 LUT 前，请先在后期体积中替换或清除引用。

<a name="7-技术说明与边界"></a>

## 技术说明

- **纯编辑器模块**：`LookSnapshotBench` 的编辑器模块不参与游戏运行。UE 可能把插件描述文件和过滤配置带入游戏包，因此游戏启动日志里仍可能出现插件名。已正式分配给关卡后期体积的标准 `UTexture2D` LUT 资产在成品游戏中可独立生效。
- **文件存放路径**：
  - `<项目>/Saved/LookSnapshotBench/`：自定义预设（`Presets/`）、风格 LUT 缓存（`Film/`）、快照、机位库、图库与导出图片。
  - `/Game/LookSnapshotBench/GeneratedLUTs/`：仅在正式套用可移植/胶片 LUT 时生成的 `UTexture2D` 资产（按内容哈希去重）。
- **`.cube` 色彩链路**：内置 7 套原创 ASC CDL 风格与外部 `.cube` 均通过 UE 原生 `OpenColorIOWrapper` 四面体采样为标准 `256×16` LUT 贴图。面向 SDR 显示空间创意风格 LUT，不做相机 Log 识别或 HDR 显示转换。
- **已加载对象与删除边界**：场景检查、调光和 **恢复布景** 仅作用于**当前已加载**的 Actor（含 World Partition 已加载区块），无法重建已被物理删除的物体。
- **展示素材说明**　画廊和宣传片中的场景、天气效果仅作演示，均不随 13 套灯光预设提供。
- **AI 使用说明**　部分 C++ 编辑器代码、13 张灯光氛围概念缩略图和插件图标使用了 AI 辅助。宣传片的配乐由 Google Flow Music 生成，音轨不随插件分发。

---

## 售后与反馈

[GitHub Issues](https://github.com/velaturia/LookSnapshotBench-Docs/issues) 是公开页面。反馈时请附上 UE 和 LightShift 版本、步骤编号、预期结果与实际现象。分享截图或日志前，请去掉个人信息、本机路径和保密的工程内容。
