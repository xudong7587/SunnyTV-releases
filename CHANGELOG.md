# 版本记录

## SunnyTV Docker 0.1.12（2026-12-26）

- 提供公开镜像的单文件 [Compose 部署配置](docker/docker-compose.yaml)，首次启动未指定密码时自动生成独立的网页访问密码。
- Docker 版独立于 Android 版编号；[部署说明](docker/README.md)。

## Sunny 1.3.15 /139

**优化电视顶部玻璃导航的慢速动画。** 调整焦点框经过玻璃边缘时的折射和整屏滑动节奏，减少 0.5 倍和 0.75 倍速下的跳动与拖影。

- 一镜到底转场保留卡片圆角。主按钮微调等设置展开后自动上移，遥控器长按左右键可连续调节。
- 背景磨砂可选清透、轻盈、柔雾或手动调节，与蒙版不透明度独立。Banner 和详情海报只在上下羽化区叠加蒙版和磨砂。移除非首页附加蒙版。
- 高性能设备首次安装默认使用 0.5 倍动画、一镜到底、10 张 Banner、30% 玻璃不透明度和 15% 背景磨砂。已保存的选择继续生效。
- 移除灯光板块和灯带控制功能，取消蓝牙扫描、连接和旧版 Android 定位权限。

官网、GitHub 和夸克提供相同的直装版。vivo 专版可在「设置 → 关于」主动发起商店更新。「Sunny 公告」默认关闭。

Android 1.3.15（139）沿用包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.14 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请在新版中重新添加媒体来源。

[官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.15/README.md)

## Sunny 1.3.14 /138

**横屏播放竖屏视频时，控制栏和实时信息按整个屏幕排布。** 视频保持原比例居中，进度条横跨屏幕，按钮和信息可以使用两侧空间。

- 连接横屏 HDMI 显示器时，即使手机正在镜像，播放器也保持横屏。
- 手机单独播放时，窗口随设备旋转。仍可手动锁定当前方向。

官网、GitHub 和夸克提供相同的直装版。vivo 专版可在「设置 → 关于」主动发起商店更新，有新版时由 vivo 应用商店下载并安装。「Sunny 公告」默认关闭。

Android 1.3.14（138）沿用包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.13 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请在新版中重新添加媒体来源。

[官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.14/README.md)

## Sunny 1.3.13 /137

**首页和媒体库的 Banner 现在可以自己调。** 在「设置 → 外观 → UI」里选择 6～12 张，默认 7 张，包含左侧大卡。预览沿用首页布局，调节时能看到小卡宽度的变化。

- 新增非首页背景高斯模糊，默认 35%。调到 0% 即可关闭。模糊和蒙版不透明度分别保存，设置页也能用，首页保持清晰。
- 在媒体库页面预览模糊效果。遥控器短按左右键调整一格，长按连续调整，松手即停。
- 可单独调整媒体库首页缩放。优化首页焦点恢复和慢速动画，在设备诊断中区分系统显示模式与应用实际帧率。

官网、GitHub 和夸克提供同一份直装版，支持应用内更新。vivo 专版通过应用商店更新，「Sunny 公告」默认关闭。

Android 1.3.13（137）沿用包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.12 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请在新版中重新添加媒体来源。

[官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.13/README.md)

## Sunny 1.3.12 /136

**改进 SP658E 灯带连接。** 开启灯带控制后，打开 Sunny 会优先直连上次保存的灯带。升级保留四角定位、亮度和固定色设置。

- 连接时如果没有收到灯带的首次状态回复，Sunny 会重新查询。
- 先等蓝牙链路稳定，再读取灯带服务。直连时优先协商数据长度，回退扫描时按原顺序读取服务。
- 已保存的灯带连续连接失败后，只要 Sunny 仍在前台且灯带控制开启，就会每分钟再尝试直连一次。退出或关闭灯带控制后停止。
- 播放中偶尔漏掉一次状态回复时，Sunny 会先重试。确认连接中断后，再自动尝试重连。

如果仍未连接，请确认灯带已通电、电视蓝牙已开启，退出手机上的 BanLanX，再到「设置 → 灯带设置 → 连接与设备」选择「连接灯带」。

官网、GitHub 和夸克提供同一份直装版，支持应用内更新。vivo 专版通过应用商店更新，「Sunny 公告」默认关闭。

Android 1.3.12（136）沿用包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.11 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请在新版中重新添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.12) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.12/README.md)

## Sunny 1.3.11 /135

**GitHub 提供 Sunny 直装版。** 直装版 1.3.11 仅与 vivo 专版同步版本号，播放功能和操作沿用 1.3.10。

- **直装版**由官网、GitHub 和夸克提供，保留「设置 → 关于 → 检查更新」。安装包不含 vivo 推送 SDK，也没有「Sunny 公告」入口。
- **vivo 专版**通过应用商店更新，新增可选的「Sunny 公告」，默认关闭。在「设置 → 关于 → Sunny 公告」中确认订阅并允许通知后，即可在支持的设备上接收公告。随时可在同一位置退订。关闭公告不影响浏览和播放。

两版均为 Android 1.3.11（135），使用相同包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.10 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请重新下载安装并在新版中添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.11) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.11/README.md)

## Sunny 1.3.10 /134

全屏点播时，收起控制栏即可使用以下快捷键。

- 按「确定」暂停，再按一次继续播放。
- 按上键进入顶部菜单，焦点落在「音频输出」。按下键进入底部控制栏，默认选中暂停或播放按钮。
- 按一次左键后退 10 秒，按一次右键前进 10 秒。连续按同一方向或按住不放，焦点会移到进度条。按住时加速移动，松开后跳到选定位置。

点播和直播都增加了退出提醒。按返回键会先关闭当前菜单或收起控制栏。控制栏已隐藏时，按返回键会看到提示，2 秒内再按一次即可退出播放。

使用手柄时，方向键移动焦点，A 键确认，B 键返回。手机和平板仍支持点按、双击和滑动。

播放时在画面左侧向下滑，亮度最低可调到 0%。自动连播下一集时保留这个亮度，退出播放后恢复系统亮度。

Android 1.3.10（134）沿用正式包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.9 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请重新下载安装并在新版中添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.10) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.10/README.md)

## Sunny 1.3.9 /133

- 修复手机横屏时部分设置分类看得见却点不动的问题。底部导航栏两侧的空白区域不再拦截点击。侧栏底部为主按钮和系统手势留出空间，放大主按钮后也能滚动到「设备与诊断」和「关于」并切换页面。
- 恢复液态玻璃主按钮图标随背景逐像素变色的效果。同一个图标跨过明暗交界时，亮背景上的笔画变暗，暗背景上的笔画变亮。滚动页面时，笔画颜色随画面变化。
- 「图标随背景变色」默认关闭，升级保留原来的开关状态。关闭时图标继续跟随深浅模式。

启用液态玻璃后，进入「设置 → 外观 → UI」，展开「主按钮微调」即可找到「图标随背景变色」。开启 Monet 时，聚焦图标使用主题色的深浅两档。遥控器聚焦后展开的文字仍按自身背景选择单一颜色。

Android 1.3.9（133）沿用正式包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.8 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请重新下载安装并在新版中添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.9) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.9/README.md)

## Sunny 1.3.8 /132

- 「设置 → 关于」把版本号移到 Sunny 名称旁。直装版在「最新版本」卡片中明确显示「检查更新」，应用商店版提供前往商店的入口。
- 手机竖屏下，「切换分类」增加展开箭头，二级菜单配上图标。快速切换栏目时，新页面从顶部开始，上一页的滚动不会带动新页面。修复切页后第一次点开的选项可能随即关闭的问题。
- 电视启动时可显示由本地缓存生成的动态海报墙。只使用当前账号和所选首页媒体库的海报，没有合适图片时显示 Sunny 标志。遥控器在首页大海报上按右换片，按左可进入「继续播放」。
- 播放信息分开显示实际输出帧率与片源帧率。播放中途缓冲时尽量保留上一帧。标准 Emby 的 STRM 资源缺少格式信息时，Sunny 会从各自的文件名补充标签，实际播放轨道和服务端信息优先。
- 液态玻璃的「主按钮微调」新增「图标随背景变色」，默认关闭。开启后，图标和文字分别按各自背景调整颜色。

Android 1.3.8（132）沿用正式包名 `fun.dunn.sunnytv` 和原签名。使用相同签名的 1.3.3 至 1.3.7 可直接覆盖升级。1.3.2 及更早版本使用旧包名，请重新下载安装并在新版中添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.8) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.8/README.md)

## Sunny 1.3.6 /130

- 同一排液态玻璃主按钮可以同时显示黑、白两种图标。滚动页面或切换海报时，图标和文字会跟随各自下方的明暗变化，遥控焦点框保留主题色。
- 在「设置 → 外观 → 颜色和质感」选用液态玻璃，再到「外观 → UI → 主按钮微调」试用清透、轻盈、柔雾三套预设。主按钮和卡片的圆角、不透明度分别保存，磨砂度、高光、阴影与边缘折射共用。电视左右键每次调整 1%，手机可以直接拖动。
- 首页「继续播放」缩略图增加进度环，片名和剩余时间更清晰。海报评分与「已看」标记采用统一底色。设置页突出当前选项，手机底栏为滑块留出空间。

Android 1.3.6（130）沿用正式包名 `fun.dunn.sunnytv` 和原签名。1.3.3 至 1.3.5 可直接覆盖升级。1.3.2 及更早版本请重新下载安装，并在新版中添加媒体来源。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.6) · [官方网站](https://sunnytv.dunn.fun/) · [解码组件源码、许可与换库说明](https://github.com/xudong7587/SunnyTV-releases/blob/main/source/v1.3.6/README.md)

## Sunny 1.3.5 /129

- 手机首次启动的隐私提示和完整政策采用 SunnyUI 液态玻璃与标准圆角。「设置 → 关于 → Sunny 隐私政策」支持离线阅读。
- 电视页横屏搜索时，左侧约三分之一显示字母、数字、退格和清除键，右侧显示输入框与频道结果。
- 绿联云移至首次连接和「添加新源」列表的首位。
- 默认开启动态取色，来源为「Banner 背景海报」，样式为「忠实 · Fidelity」。已保存的动态取色偏好继续生效。
- 暂时隐藏「媒体来源」中的 CloudDrive2 新增入口。已有连接可以继续使用和编辑。
- 沿用正式包名 `fun.dunn.sunnytv` 和原发行证书，从 1.3.3 或 1.3.4 覆盖升级时保留应用设置。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.5) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [官网隐私政策](https://sunnytv.dunn.fun/privacy.html) · [解码组件源码与许可](source/v1.3.5/README.md)

## Sunny 1.3.4 /128

- 首次进入本版时显示隐私说明和完整政策入口。同意后才初始化媒体配置、连接已有媒体来源或检查更新。选择不同意会退出，本次选择同意的政策版本仅保存在设备上。
- 手机竖屏和电视横屏都可阅读首次启动的隐私说明。「设置 → 关于 → Sunny 隐私政策」可以离线阅读完整政策，官网也提供公开政策页面。
- 沿用正式包名 `fun.dunn.sunnytv` 和原发行证书，从 1.3.3 覆盖安装可保留已有设置。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.4) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [官网隐私政策](https://sunnytv.dunn.fun/privacy.html) · [解码组件源码与许可](source/v1.3.4/README.md)

## Sunny 1.3.3 /127

- 正式 Android 包名改为 `fun.dunn.sunnytv`，沿用原发行证书。旧版可以和新版并装，两版各自保存媒体来源和本地设置。
- 横屏把字母和数字快捷键放在左侧约三分之一宽度，维持原尺寸和形状。右上搜索输入框与按钮对齐，结果在下方。
- 竖屏保留原有布局，输入框和搜索按钮对齐。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.3) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.3.3/README.md)

## Sunny 1.3.2 /126

- 「设置 → 关于」显示 App 备案号 **京ICP备2026077677号-2A**。点按备案号可打开工信部查询页。
- 改善首页冷启动。Banner 图片加载期间使用当前主题底色，图片就绪后显示羽化蒙版，动态取色等待首张有效图片。
- 沿用现有安装包身份和签名，可从 1.3.1 覆盖升级。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.2) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.3.2/README.md)

## Sunny 1.3.1 /125

- 手机连续播放剧集时，手动滑动调节的亮度和音量会延续到下一集，退出播放后恢复手机原有设置。
- 改善续播和片尾自动换集时的进度保存。应用内检查更新超时后会提示重试。
- 修复媒体来源读取异常时的恢复入口、设置二级菜单的遥控焦点，以及选择弹窗在屏幕阅读器中的选中提示。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.1) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.3.1/README.md)

## Sunny 1.3.0 /124

- 维护版本，延续按设备档位调整弹出卡片和外接显示器适配。
- 沿用现有安装包身份和签名。可从 1.2.9 覆盖升级，保留媒体来源、偏好和播放记录。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.3.0) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.3.0/README.md)

## Sunny 1.2.9 /123

- 设置、片源、字幕、音轨和播放选项按当前窗口的可用宽高和界面缩放布局。手机横竖屏分别留边，较长的选项列表可滚动。
- 电视和外接屏的 4K 窗口按电视布局比例显示。分辨率设置显示实际生效的档位，设备诊断可查看应用窗口和外接显示器信息。
- 「优先外接显示器」可在支持多屏应用且仅有一块可用外接屏的设备上，把 Sunny 打开在该屏幕。
- 沿用原包身份和签名，可覆盖安装 1.2.8 并保留媒体来源、偏好和播放记录。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.2.9) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.2.9/README.md)

## Sunny 1.2.8 /122

- Android 桌面、应用内界面与官网统一使用 Sunny。
- 可直接覆盖安装旧版，保留媒体来源、偏好设置和播放进度。

[下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest)

## 1.2.7 /121

- Banner 在新背景加载期间保留上一张图和最近一次成功的 Monet 取色。新图到位后平滑过渡，蒙版色随新取色渐变，修复切换时的紫红色闪屏。
- 同一剧集切换单集时沿用画面裁切或适应。手动选择的字幕在可匹配的轨道中沿用，关闭字幕的选择也随剧集保存。
- 续播以总时长的 95% 判断是否接近播完，并保留有效的毫秒级观看进度，修复一两分钟的短剧容易提前跳到下一集的问题。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.2.7) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest) · [解码组件源码与许可](source/v1.2.7/README.md)

## 1.2.6 /120

- 关于页简化介绍，分层展示当前与最新版本、四种更新渠道、自动更新和开发者说明。
- 开启自动更新前选择官网或 GitHub 默认下载方式，官网提示可能较慢；取消不启用，开启后可修改，版本查询来源与下载选择分别保存。
- 设置及灯带的开启/关闭项统一为随当前主题变化的拨块，适配现有16种材质；多选设置继续使用选择器，媒体库成员继续勾选。
- 纸页暗纹改为水平横线；金属采用细密不规则拉丝，大理石采用天然不规则主脉、次脉及分支。金属和亚麻凹槽不叠纹理，拨块保留材质。
- 大理石、金属、浮雕、瓷面、纸页、亚麻增加克制的槽凹、块凸层次；设置聚焦框统一在卡片内部留出间隙，四角均为圆角。
- 保留原有默认档位、已保存偏好、Banner横竖槽位及正常图片优先级，播放器与液态玻璃光学路径保持。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.2.6) · [实际最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest)

## 1.2.5 /119

- 版本检查默认使用官方服务器，不可用时回退 GitHub，支持手动保存 GitHub 查询选择。
- 更新页提供官方服务器、GitHub、官网和夸克等渠道，沿用下载校验与系统安装确认。
- 多季详情完整显示所有季，选集以 S/E 季集号区分。
- Banner 按实际显示区域与图片比例请求图片；保留正常槽位横竖方向、优先级和季集归属，仅对应方向缺失或加载失败时允许另一方向裁切补位；同图最多一次质量补充，源图低清不反复重试。
- 保留多个原生背景索引和父级缩略图；缺少方向时有界补充最新单集候选，失败或超时仍保留已有图片。

[完整发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.2.5) · [下载最新版](https://github.com/xudong7587/SunnyTV-releases/releases/latest)

## 1.2.4 /118

- 支持未加密蓝光 ISO 的单片段正片播放，支持续播与进度跳转。
- 修复 Emby 播放地址缺少 ISO 格式信息时出现的3003错误，保留认证作用域与原画入口。

[发行说明](https://github.com/xudong7587/SunnyTV-releases/releases/tag/v1.2.4)

更早的发行说明和安装包继续保留在 [Releases](https://github.com/xudong7587/SunnyTV-releases/releases)。
