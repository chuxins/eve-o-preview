# EVE-O Preview

[English](README.md) | 简体中文

随时掌握你的 EVE 角色动态，点击或热键即可在客户端之间切换。自由排布实时预览、组建角色轮换分组，并为你的舰队调节帧率与音频。

**所有功能均免费。** 目前支持 Windows。

[下载 EVE-O Preview](https://github.com/EveOPlus/eve-o-preview/releases/latest) · [加入 Discord](https://discord.gg/HzQHBtTEcB) · [报告 Bug](https://github.com/EveOPlus/eve-o-preview/issues)

*本指南跟随当前源码；较旧的发行版界面可能不同。升级时请先看发布说明。*

[快速开始](#从这里开始) | [查找某项设置](#找到你需要的设置) | [角色轮换](#在舰队中轮换角色) | [主题](#主题与右键菜单) | [备份](#配置档备份与更新) | [疑难排查](#疑难排查与帮助)

## 从这里开始

1. 从 [Releases](https://github.com/EveOPlus/eve-o-preview/releases/latest) 下载应用 ZIP 包，而不是源码压缩包。把**整个压缩包**解压到你选定的文件夹，并保持随附文件在同一目录。
2. 若尚未安装，请从 [微软](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) 安装 **.NET 10 Windows x64 运行时**。当前应用使用 .NET 10，不需要开发者 SDK 或 Windows Desktop 运行时。
3. 把每个 EVE 客户端的显示模式设为 **固定窗口（Fixed Window）** 或 **窗口模式（Window Mode）**。独占全屏不被预览支持。
4. 运行 `EVE-O Preview.exe` 并登录角色。两者启动顺序不限。如果设置窗口没有出现，双击系统托盘里的 EVE-O 图标（包括隐藏图标区）。
5. 点击某个角色的预览即可切换到该客户端。右键预览可 **移动**、**全部调整大小** 或 **调整大小 > 单独调整**，用来排布画面。
6. 打开 **Previews & layout（预览与布局）** 调整尺寸、标题与高亮；打开 **Switching & hotkeys（切换与热键）** 设置角色轮换。

请使用 .NET 10 支持的 Windows x64 系统。EVE-O Preview 只支持 Windows，Linux 与 macOS 不受支持。

**已经在用 EVE-O？** 先备份[配置档与全局设置](#配置档备份与更新)，完全退出旧版本，然后解压新版本。界面想回到熟悉的紧凑布局，可在 **Appearance → Legacy（外观 → 传统）** 切换。

### （可选）信任 EVE-O Preview 根证书

信任 EVE-O Preview 的根证书后，其签名证书即被系统信任，有助于减少误报以及 Microsoft Defender / SmartScreen 的告警。

按 **Windows+R**，输入 `powershell` 并回车。粘贴以下命令，并同意管理员权限提示：

```powershell
Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile -ExecutionPolicy Bypass -Command', '$ErrorActionPreference = ''Stop''; $certPath = Join-Path $env:TEMP ''EveoPreviewRootCA.crt''; try { Invoke-WebRequest -UseBasicParsing -Uri ''https://github.com/EveOPlus/eve-o-preview/releases/download/10.0.0.4/EveoPreviewRootCA.crt'' -OutFile $certPath; Import-Certificate -FilePath $certPath -CertStoreLocation ''Cert:\LocalMachine\Root'' } finally { Remove-Item -LiteralPath $certPath -ErrorAction SilentlyContinue }'
```

该命令会下载本项目的公开根证书并把它加入计算机的**受信任的根证书颁发机构**存储，以信任 EVE-O Preview 的证书颁发机构；临时下载的文件随后会被删除。详情见微软的 [Import-Certificate 文档](https://learn.microsoft.com/en-us/powershell/module/pki/import-certificate)。

**以后要移除该信任：** 按 **Windows+R**，输入 `certlm.msc` 并同意管理员提示。在 **受信任的根证书颁发机构 > 证书** 中右键 **Eve-O Preview Root CA**，选择 **删除** 并确认。只删除这一个证书即可。EVE-O Preview 及其设置会保留，但 Windows 的安全告警可能会重新出现。参见微软的[证书管理器说明](https://learn.microsoft.com/en-us/dotnet/framework/wcf/feature-details/how-to-view-certificates-with-the-mmc-snap-in)。

## 找到你需要的设置

| 我想…… | 去哪里 |
| --- | --- |
| 一眼看到整支舰队 | **Overview（总览）** |
| 选择哪些角色显示预览 | **Clients（客户端）** |
| 为其他应用生成缩略图 | **Clients > Other applications > Add application**（浅色/深色） |
| 把缩略图停靠到可复用的屏幕区域 | **Regions（区域）**（浅色/深色） |
| 在 EVE 登录界面之间轮换 | **Switching & hotkeys > Global shortcuts > Cycle login clients**（浅色/深色） |
| 让已关联的登录界面进入角色轮换 | 选中某个轮换分组，然后勾选 **Group shortcuts > Include login clients**（浅色/深色） |
| 修改预览尺寸、透明度或悬停缩放 | **Previews & layout → Size & zoom** |
| 自定义角色名、字体、颜色与边框 | **Previews & layout → Title & highlight** |
| 修改可见性、窗口定位或关闭到托盘行为 | **Previews & layout → Window behavior** |
| 设置轮换热键或重排角色顺序 | **Switching & hotkeys** |
| 限制帧率、管理 CPU 亲和性或静音指定音效 | **Performance & audio** |
| 克隆、重命名或切换配置 | 顶部 **Profile** 下拉 → **Manage profiles…** |
| 显示伤害、维修、星系或承伤闪光 | **Augments**；标题/星系位置在 **Title & highlight** 中设置 |
| 选择主题或自定义缩略图右键菜单 | **Appearance** |
| 打开文档、Discord 或项目信息 | **Help & about** |
| 彻底停止 EVE-O | **Help & about** 旁边的 **Exit** |

**找不到某个设置？** 在现代化工作区按 **Ctrl+K** 搜索。搜索同时识别旧称（如 “thumbnail”、“overlay”）与新名称。传统界面在 **About → More… → Search settings…**。

## 日常操作

以下手势作用于鼠标所指的预览。

| 操作 | 控件 |
| --- | --- |
| 切换到某个角色 | 左键点击其预览 |
| 最小化该角色 | Ctrl+点击，或右键 → **Minimize** |
| 最小化所有 EVE 客户端 | 右键 → **Minimize all** |
| 返回上一个非 EVE 应用 | Ctrl+Shift+点击某个预览 |
| 移动预览 | 右键 → **Move**，再点击完成；按住右键拖动也可开始移动 |
| 移动时跳过吸附 | 按住 Shift；离吸附边缘更远即可脱离 |
| 调整单个预览大小 | 右键 > **Resize > Resize individual**，再点击完成 |
| 按比例调整全部预览 | 右键 > **Resize all**，再点击完成 |
| 多选预览一起移动或缩放 | 按住 Shift 依次右键每个预览；被选中的预览显示黄色边框 |
| 移动或缩放所选组 | 在任一选中预览的菜单中选择 **Move** 或 **Resize**，再点击完成 |
| 把某个预览移出选择 | 再次 Shift+右键它；在选区外普通点击也会清空选择 |
| 撤销上一次预览编辑 | 右键任意预览选择 **Undo**（浅色/深色） |
| 让某个预览匹配其客户端 | 右键 > **Resize > Reset aspect ratio to client** |
| 让后续缩放保持比例 | 在任意预览菜单勾选 **Resize > Maintain aspect ratio**；对所有预览生效 |
| 临时保持比例并跳过吸附 | 缩放时按住 Shift |
| 临时跳过某个角色的轮换 | 右键 → 跳过轮换选项；再次选择即恢复 |

### 关闭窗口与退出程序

新配置档默认启用**关闭到系统托盘**：点击 **X** 只隐藏工作区，EVE-O 继续运行。双击托盘图标可重新打开。该设置也会让 EVE-O 从托盘启动。

要完全停止，使用 **Help & about** 旁的 **Exit**，或托盘菜单里的 Exit。若希望 X 直接退出，关闭 **Close to the system tray**。已有配置档会保留其已保存的偏好。

### 保存变更

多数开关即时保存。带 **Apply** 的字段需点击 Apply 或按回车生效；**Discard** 放弃未提交的修改。预览编辑器可以在应用前预览标题与高亮的草稿效果。请留意工作区显示的保存状态，尤其是在出现校验错误之后。

切换配置档或退出时会询问是否丢弃未提交的修改。关闭到托盘则会保留这些修改。

## 让预览更好用

在 **Previews & layout** 中：

- **Size & zoom：** 设置统一的预览尺寸与透明度，启用悬停缩放，并选择预览放大时保持不动的锚点。
- **Title & highlight：** 选择字体、样式、文字与描边颜色、描边宽度与位置。活动角色的边框可单独设置。编辑时始终显示紧凑的标题与边框示例。**Actual size** 与 **Fit width** 控制其缩放；在示例内滚动可检查大字体或偏移。活动角色与跳过标记的示例控件并排放在其下方。示例优先使用已登录角色名，其次为已保存的离线角色，最后为 “EVE - Sample Name”；名称可编辑以便测试。它还会尝试截取某个已打开客户端的静态画面作为背景。该图像在 EVE-O 运行期间保存在内存中；**Refresh image** 可重新截取。若无法截取，标题与边框仍可在纯色背景上使用。
- **Window behavior：** 让预览保持置顶、隐藏活动角色的预览、离开 EVE 时隐藏预览，或记住游戏窗口位置。可以为每个活动角色保存独立的预览布局。

**Clients** 页面保存每个角色的预览可见性（属于当前配置档）。**Hide all previews** 是不改动布局就清空屏幕的快捷方式。

关闭“记住游戏窗口位置”或“每角色独立布局”会清除相应的已保存位置。想反复试验再回到原状，请先克隆配置档。

### 用 Regions 排布缩略图

在浅色或深色界面打开 **Regions**，选择 **Add region**。显示器预览会显示你的显示布局与区域位置；点击区域即可选中。打开 **Edit regions on screen** 会显示带描边的黄色方框。拖动方框可移动，拖动边缘或角可缩放。用 **Save name** 修改名称。位置与尺寸在屏幕上直接编辑，并受预览尺寸限制。按 Escape 退出编辑模式。

选中区域后勾选一个或多个 **Assigned clients**。列表合并了任意轮换分组中的角色、当前检测到的 EVE 客户端以及可选的其他应用；不相关的历史记录会被排除。它们的缩略图会自动采用该区域的位置与尺寸。共用同一区域的客户端会重叠在那里，并保持正常的活动预览层序。区域与指派属于当前配置档，并在被指派的客户端回归时生效。**Enable regions** 可整体开关该功能，关闭时会保留模板与指派。

区域移动与缩放使用 **Snap previews together**，会对齐到其他区域、可见缩略图以及每台显示器的边缘。缩略图使用相同的参考线与磁性脱离。按住 Shift 可跳过吸附；缩放时 Shift 同时保持起始比例。

开启拖动停靠后，移动单个缩略图会显示黄色区域高亮。把指针移入或靠近区域时，轮廓会加强并显示 **Release to dock**。松开即指派该缩略图并匹配区域的位置与尺寸。该行为适用于 **Move**、按住右键拖动以及窗口边框拖动。按住 Shift 可跳过停靠。

开启 **Dock and undock with right-click drag** 后，按住缩略图右键拖到另一个高亮区域即可转移。在区域之外松开则在该位置脱坞。关闭该选项会禁用自动停靠与脱坞；已指派的缩略图会保持锁定，直到你在右键菜单中选择 **Undock**。脱坞会移除指派但保留当前的位置与尺寸，从而可自由移动与缩放。悬停缩放、组选择与 Resize all 都不会移动已停靠的缩略图。已停靠的缩略图无边框，正好贴合黄色轮廓。

完成后关闭编辑模式。离开 Regions 页面、隐藏工作区或切换配置档都会关闭黄色方框。**Remove region** 会移除区域及其指派，并把相关客户端恢复到各自保存的布局。

### 预览其他应用

在浅色或深色界面打开 **Clients > Other applications > Add application**。点击下拉框可看到带窗口的运行中应用；也可输入以跳转，回车选择。点击 **Add** 启用其缩略图。

该可执行文件的所有运行实例都会获得缩略图，并以进程名与 PID 标注。应用选择保存在当前配置档。实例的位置与可见性按当前 PID 记录，因此应用以不同 PID 重启后不会延续。用 **Remove** 停止其预览。

应用必须有主窗口才能预览；纯后台进程不会出现在列表中。EVE 客户端会自动发现。帧率限制、音频静音、CPU 分配与缩略图增强只对 EVE 客户端（以 `exefile.exe` 识别）生效。

## 缩略图增强（Augments）

在浅色或深色界面打开 **Augments → Log setup**，启用 **Read EVE logs**。先在 EVE 中开启游戏消息日志与本地（Local）聊天日志；通常的日志目录会被自动识别，也提供高级目录选择器用于其他位置。若缺少 FC 静态数据，会先询问是否下载；取消后基础日志读取与增强仍可用，仅依赖物品的模拟会被禁用。

**Thumbnail augments → All thumbnails** 是整支舰队的共享设置。简单模式以 Classic 的 alpha + DPS 主题起步，并在角色名下方显示当前星系。高级模式可分别设置位置/顺序、字体，以及伤害、武器、维修各自的颜色与图标。每个客户端也可单独覆盖。承伤指示可在标题、整个缩略图或两者上闪烁或淡入，并可设置统一颜色、间隔、时长以及 NPC/玩家过滤。

把标题/星系放在 **Previews & layout → Title & highlight**，把 DPS 区块放在 **Thumbnail augments → Advanced → Position & order**。两者都提供九个位置；位置一致时标题/星系会叠加在 DPS 之上。行序可配置。**Simulate** 使用标准 T2 武器/弹药或某个 NPC 阵营/舰船，并走真实显示路径；停止后临时统计会消失。

首次设置、伤害证据、模拟、离线使用与升级说明见 [Augments 指南](src/docs/augments/README.md)。Augments Overview 可从紧凑行打开每个角色的伤害、维修与行程详情。

## 在舰队中轮换角色

1. 打开 **Switching & hotkeys**，创建或选择一个轮换分组。
2. 给它起个便于识别的名字，例如 DPS、Logi 或 Scouts。
3. 把运行中的角色加入其顺序列表。
4. 拖动行来排序。行旁的箭头按钮仍可用于微调。使用角色顺序区右上角的展开按钮，可在当前 EVE-O 窗口内获得更多空间，完成后返回。
5. 设置前进热键，以及可选的后退热键。每个方向都支持一个备用绑定。只含一个角色的分组相当于直接切换到该角色。

请选择不与常规 EVE 操作冲突的快捷键。若希望按住修饰键时也生效，请把该组合一并配置。

### 在登录界面轮换

这些选项在浅色与深色界面均可用，即使所有 EVE 窗口标题都是 “Eve”。

**使用专用登录快捷键：** 打开 **Switching & hotkeys > Global shortcuts**，录制 **Cycle login clients**。每按一次会按缓存的数字账号 ID 选择下一个 EVE 登录窗口；若账号 ID 不可用则按 PID 排序，PID 用于打破平局。序列循环，并在客户端出现角色名后自动排除该客户端。该快捷键默认未绑定。

**使用现有轮换分组：** 选中某个分组，在 **Group shortcuts** 下启用 **Include login clients**。该选项默认关闭，并按分组分别保存。其前进/后退快捷键沿用已保存的角色顺序，规则如下：

- 仅当缓存把该进程与角色关联到同一账号时，登录窗口才占用某角色的槽位。运行中的具名角色优先。
- 每个已关联的登录窗口在每轮中只出现 **一次**，即使分组重复同一角色三次，或包含该账号的三个不同角色。它使用已保存顺序中第一个“不可用角色”的位置，两个方向一致；该角色的“跳过”设置同样生效。
- 缺少关联，或同一账号存在多个登录进程时，会从分组中省略。专用登录快捷键仍可按账号/PID 顺序到达这些窗口。

两种方式都只切换窗口，不会替你选择或登录角色。

### 临时把某个角色移出轮换

若某角色已回到空间站或不参与战斗，可在顺序编辑器中使用其跳过控件，或右键其预览。跳过对当前配置档的**所有轮换分组**生效，不会移除角色，也不改变其顺序位置。

默认会在其预览标题旁显示一个红色斜杠圆圈。可在 **Title & highlight** 中更换标记或颜色。即使隐藏角色名，该标记仍会显示。准备好后重新启用即可；跳过是临时的会话状态，按配置档分别记录，切换回来仍会保留，EVE-O 重启后重置。

## 主题与右键菜单

在 **Appearance** 中选择 **Light**、**Dark** 或 **Legacy**。应用主题对所有配置档生效。可在 **Profiles** 中为配置档设置强调色，便于区分不同配置；这与角色高亮颜色无关。

Legacy 重现旧的紧凑设置布局。它是新 UI 的一个主题，因此部分控件已更新，而熟悉的设置大致保留在原位。

### 从旧界面迁移？

| 旧标签页 | 新位置 |
| --- | --- |
| General | **Previews & layout → Window behavior**；CPU 亲和性在 **Performance & audio** |
| Thumbnail | **Previews & layout → Size & zoom** |
| Zoom | **Previews & layout → Size & zoom** |
| Overlay | **Previews & layout → Title & highlight** |
| Active Clients | **Clients** |
| Cycle Groups | **Switching & hotkeys** |
| FPS / Audio | **Performance & audio** |
| Profiles | **Profiles** |
| About | **Help & about** |

在 Legacy 中，主题选择器位于左下角。更多设置（含菜单自定义）在 **About → More…** 下。

### 自定义缩略图菜单

打开 **Appearance → Thumbnail right-click menu**。拖动操作行与分隔行可重排、插入或删除分隔线，并可独立于工作区选择菜单主题。风格包括 Graphite、Midnight、OLED Black、Nebula、EVE Carbon 以及四种帝国配色，另有浅色与深色。

现代菜单的默认顺序是 Minimize、Minimize all、分隔线、Skip cycling、分隔线、Move、Resize all、Resize。Resize all 与 Resize 子菜单都可在根层级重排。**Reset** 会恢复该布局。若把 Minimize 放在首位，快速双击右键即可打开菜单并选中 Minimize。若更希望该操作在指针下生效，请把 Skip cycling 放在首位。

同一时间只保留一个缩略图菜单。打开另一个会关闭前一个。点击菜单外部或再次点击其缩略图即可关闭。嵌套菜单内的点击仍然有效，包括快速第二次右键操作。

在浅色与深色界面中，**Resize > Resize individual** 只改变被点击的预览。**Reset aspect ratio to client** 也只影响该预览，在尺寸限制允许的范围内匹配当前客户端区域。若操作不可用，请先恢复被最小化的客户端。**Reset to default size** 会移除该预览的独立尺寸覆盖。

在浅色与深色界面中排布一组预览：按住 **Shift** 依次**右键**每个预览。选中的预览会显示**黄色**轮廓，即使关闭了活动客户端高亮。它们的组菜单提供 **Move**、**Resize**、**Reset Aspect Ratio**、**Reset Size**，以及在适用时提供 **Skip Cycling** 或 **Resume Cycling**。Shift+右键也能在菜单打开时选中其下方的预览；松开后新菜单才会打开。移动会保持所选预览之间的间距；缩放会一起缩放它们的尺寸并保持各自比例与位置，任一项达到尺寸限制时停止。未选中的预览、离线尺寸与默认尺寸不受影响。点击完成，或在已选中的预览上按住右键移到目标位置后松开。

**Reset Aspect Ratio** 会让每个所选预览匹配其各自的客户端；若任一被选客户端的尺寸无法读取（例如已最小化），该操作不可用。**Reset Size** 只移除所选预览的尺寸覆盖。**Skip Cycling** 仅在选区中无人被跳过时出现；**Resume Cycling** 仅在全部被跳过时出现。混合选择时两者都不显示。该变更对所选角色在本次会话中生效。

再次 Shift+右键可移除某个成员。普通左键点击，或在所选预览及其菜单之外点击，会清空选择。选择是临时的；由此产生的尺寸与位置按当前配置档的常规保存行为保存。所选预览不会悬停缩放。Legacy 保留其原有手势与菜单。

**Undo** 会在移动、缩放、重置比例/尺寸或 Skip/Resume 之后出现在单个与组右键菜单中。它一步恢复最近一次编辑，包括整个组或 Resize all 的每个成员。未产生位移的点击会保留先前的 Undo。历史仅在本次会话内有效，并在应用配置档或相关客户端关闭/更换角色时清除；没有重做，也没有多步历史。

**Maintain aspect ratio** 由所有缩略图共享，并保存在当前配置档。它会在后续的单独、窗口边框以及数值尺寸变化中保持每个缩略图的起始比例。**Resize all** 总会把所有预览（包括离线客户端的已保存尺寸）按同一系数缩放，保持相对尺寸与比例。任一预览达到配置的尺寸限制时停止缩放。位置保持不动。尺寸与该共享复选框会在常规保存、重启与配置档切换后保留；旧配置档使用默认尺寸，且该复选框为关闭。

移动与缩放使用 **Snap previews together**，包括窗口边框手势，参考目标为相邻预览的边缘与每台显示器的边缘。比例锁定会在吸附时保持比例；按住 Shift 可临时跳过吸附。Resize all 会吸附到相邻预览固定的左/上边缘（因为它们的右/下边缘也会随之移动）；所有显示器边缘仍是目标。最小/最大尺寸限制依然有效。若某客户端的比例无法同时满足两个限制，将采用最接近的允许尺寸。Legacy 保留其原有的直接 Resize 操作；需要单独的 Resize 子菜单请使用浅色或深色界面。

## 性能与音频

**Performance & audio** 为活动客户端、后台客户端以及轮换中的预测下一个客户端提供独立的帧率上限。启用 **Limit client frame rates** 后生效。限制为 **0** 表示不限制。过低的后台上限会让切换感觉迟钝，请按你常用的客户端数量调整。

自动 CPU 亲和性会按活动与预测角色分配处理器资源。选择性静音包括 **Mute Jump Gate Tunnel** 与 **Mute Asteroid Belt Warp In**。高级用户可输入逗号分隔的自定义音频事件 ID 列表。

## 配置档、备份与更新

配置档保存玩法设置、预览布局、轮换分组、角色可见性以及配置档强调色。使用顶部 **Profile** 下拉切换配置。选择下拉底部的 **Manage profiles…** 可在试验前克隆一份可用配置，或重命名、删除不再需要的配置。Legacy 保留其 **Profiles** 标签页。**Default** 不可删除。EVE-O 目前总是从 Default 启动，而不会记住上次选择。

应用主题、缩略图菜单布局/风格以及 Augments 的设置/历史是全局的，跨配置档共享。

### 设置保存在哪里

EVE-O 会先查找可执行文件旁的现有 `Profiles` 文件夹，其次查找 `%LOCALAPPDATA%\Eve-O Preview`。若不存在任何配置档，它会尝试在可执行文件旁创建，若该位置不可写（例如安装在 Program Files）则回退到 Local AppData。

| 数据 | 位置 |
| --- | --- |
| 每个配置档 | `Profiles\<配置档名>\EVE-O Preview.json` |
| 全局偏好 | `EVE-O Preview.settings.json`，位于解析出的 Profiles 文件夹旁；必要时回退到 Local AppData |
| 战斗历史 | `Logs\Combat.sqlite`，位于全局偏好旁；本地 SQLite，自动升级 |
| 离线静态数据 | `StaticData`，位于全局偏好旁；升级后可继续复用 |

要备份或迁移设置：**退出 EVE-O**，然后复制整个 `Profiles` 文件夹、全局设置文件、`Logs` 与 `StaticData` 目录。更新应用时请保留这些文件。若设置像是丢失了，请检查两个存储位置，以及是否启动了另一份 EVE-O。

### 高级设置

所有可配置项都在 EVE-O 的设置窗口中，无需编辑 JSON 文件。以下变更属于当前选中的配置档。

在 **Previews & layout → Advanced** 中可配置：

| 设置 | 作用 |
| --- | --- |
| Snap previews together | 让预览与区域编辑器对齐到相邻边缘与屏幕边界，并显示参考线；按住 Shift 跳过 |
| Delay before hiding | 在离开 EVE 后延迟隐藏预览；以秒输入，向上取整到下一次客户端检查 |
| Resize limits | 同时设置最小与最大宽高；当前预览尺寸会调整以适配 |
| Client check interval | 每 300–1000 ms 检查客户端并更新预览属性；它**不**控制游戏帧率或预览实时帧率 |
| Use compatibility capture | 实时预览不可用时改用较慢的静态画面预览；更改会重建预览窗口 |
| Login preview position | 设置登录界面预览的位置，支持负坐标以适配位于主显示器上方或左侧的屏幕 |

使用 **Apply changes** 保存。隐藏延迟以“客户端检查次数”计，若修改检查间隔请留意其显示时长。在 **Legacy** 中打开 **Thumbnail → Advanced preview settings**（也可从 General 进入）。

针对单个角色，打开 **Clients → Character colors & minimization**。选择一个已知角色，或输入离线角色名后选择 **Edit**。你可以：

- 用调色板、自定义取色器或颜色代码为该角色设置独立的活动边框颜色。高亮需在 **Title & highlight** 中启用。
- 选择 **Use the profile's border color** 移除其颜色覆盖。
- 勾选 **Keep open when switching characters** 使其免于自动最小化。手动最小化仍然有效。

选择 **Save character settings** 应用，或 **Discard character edits** 撤销未提交的修改。在 Legacy 中打开 **Active Clients → Colors / priority**。标题编辑器也会链接到这些角色设置，设置搜索同时包含旧 JSON 属性名。

## 疑难排查与帮助

| 问题 | 先检查 |
| --- | --- |
| EVE-O 在运行，但没有设置窗口 | 双击系统托盘图标；检查 Windows 的隐藏图标区 |
| 某个角色的预览缺失 | 检查 **Clients**、**Hide all previews**，以及 **Window behavior** 中的可见性设置 |
| 预览是黑的或不更新 | 确认 EVE 处于固定窗口或窗口模式，并恢复游戏窗口；若仍存在，请在反馈时说明显示模式以及客户端是否被最小化 |
| 某个角色不在轮换中 | 检查分组成员、顺序以及临时跳过标记 |
| 标题与编辑器显示不一致 | 应用修改，比较 Actual size 与 Fit width，并检查是否有每角色的活动边框覆盖 |
| 某项设置没有保存 | 查找 Apply、校验反馈或 Retry；确认当前配置档 |
| 应用要求安装运行时 | 安装 **Windows x64 的 .NET 10 Desktop Runtime**，而不只是基础 .NET 或 ASP.NET 运行时 |
| 移动或升级后设置消失 | 检查上述便携与 Local AppData 两个存储位置 |

需要帮助？[来 Discord 打个招呼](https://discord.gg/HzQHBtTEcB)。[报告 Bug](https://github.com/EveOPlus/eve-o-preview/issues) 时请附上 **Help & about** 中的版本、复现步骤、主题、客户端数量以及相关显示设置。随附的 **Launch Eve-O Preview with Verbose Logging.cmd** 可收集更详细的信息。分享日志前请先检查，因为其中可能包含角色名与本地路径。

ESI 角色登录尚不可用。基于日志的战斗统计、模拟与缩略图配置已在 Augments 中提供。

## 在新伊甸说声谢谢

我喜欢把时间投入到 EVE-O，让你能享受自己的时间。一份 ISK 礼物意味着更少的刷怪时间，更多用来改进工具、帮助同袍，以及出站开火的时间。

若想表达心意，请在 EVE 中搜索 **Aura Asuna**，打开其角色菜单并选择 **Give Money**。角色 ID：95465372。你也可以在工作区打开 **Say thanks → Learn more** 查看捐赠详情，并复制名称。

所有功能免费，捐赠完全自愿。感谢与 EVE-O 同行，新伊甸见。

Aura Asuna o7

## EVE Online 与第三方工具

EVE-O 只在客户端之间切换焦点，不会把你的键盘或鼠标输入广播到多个客户端。请在遵守 [EVE Online 的 EULA](https://www.eveonline.com/legal/eula) 的前提下使用。历史上关于旧版 EVE-O 的讨论不构成对当前应用每项功能的认可。若发现可能违反规则的行为，请反馈给维护者。

## 贡献、致谢与许可

源码导航与开发说明见 [src/README.md](src/README.md)。构建、测试与发布工具见 [构建与测试指南](src/docs/ai/build-and-test.md)。

由 **Aura Asuna** 维护。最初由 **StinkRay** 创建，并感谢此前的维护者 **Phrynohyas Tig-Rah**、**Makari Aeron** 与 **StinkRay**、**CCP FoxFour**，以及 EVE-O 的贡献者与社区。

[原始仓库](https://bitbucket.org/ulph/eve-o-preview-git) · [EVE 论坛帖](https://forums.eveonline.com/t/4202)

Copyright © 2026 Aura Asuna。以 GNU GPLv3 发布（见 [src/Eve-O-Preview/LICENSE.txt](src/Eve-O-Preview/LICENSE.txt)），不提供担保。`b8b25d9` 之前的提交仍可按 MIT 使用；之后的提交以 GPLv3 提供。

EVE Online 及其相关名称、标志、美术与角色均为 Fenris Creations（FC）的知识产权。EVE-O Preview 是独立项目，与 Fenris Creations（FC）无关联，也未获其背书。其他商标归各自所有者所有。
