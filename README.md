# Assosar Hybrid Themes · Flour Paper

Flour · Paper 是 Assosar Hybrid 的桌面主题包：暖白纸面、蓝色焦点、圆角、轻磨砂，以及按导航方向入场的 280 ms 过渡。它是 Flour 的 **Paper** 皮肤的适配，不是扩展端默认的 **System** 皮肤，也不移植扩展的登录、壁纸、仪表盘和业务代码。

## 使用

1. 打开支持 `assosar.theme/1` 的 Assosar Hybrid。若已内置 **Flour · Paper**，直接进入「设置 → 外观 → 界面主题」。
2. 若未内置，在「插件市场 → Git 仓库」安装 `https://github.com/RainCatStar-lit/Assosar-Hybrid-Themes.git`。Git 安装需要本机 Git；安装后主题仍是停用状态。
3. 在外观设置选 **Flour · Paper**，或在插件市场启用。选「经典（默认）」随时恢复；无需重启，同一数据目录只使用一个主题。

## 创建自己的主题

根目录的 `plugin.json` 与 `theme.json` 就是可安装样例；不需要构建。复制到自己的仓库，换一个唯一 ID、名称和版本，按[作者接口与 LLM 模板](https://github.com/RainCatStar-lit/Assosar-Hybrid/blob/main/docs/plugin-sdk.md)修改令牌和预设位置。宿主源码提供 `npm run desktop:validate-theme -- <主题目录>`，安装时也会使用同一规则校验。不要加 `entry` 或写 CSS/JS，主题文件不允许引用网络或外部素材。

## 设计来源

- 参考 [Flour 合并分支 `ac04a69`](https://github.com/RainCatStar-lit/Assosar-Sendelta_Extention/tree/ac04a69c5622bad9eac90f237be036fe8f13531c2d1dab5a2979ae139e84f855)（扩展 manifest 标记 `0.8.4-beta-2`，[PR #18](https://github.com/RainCatStar-lit/Assosar-Sendelta_Extention/pull/18)）。感谢 RaincatSky（RoseDelta / Assosar）、AtheNoctua 的 A 工作台与玻璃样式，以及 flour1sh1ng 的 [Paper 与导航过渡](https://github.com/RainCatStar-lit/Assosar-Sendelta_Extention/commit/0dee642a7dce76bac6367385fa6c3db2b2bfc2de17f0df0cf6d958cf53426fb4)。
- 保留 Paper 的底色、面板、侧栏、墨色；适当加深辅助文字并使用深蓝交互色。磨砂使用宿主的固定参数，保留 Hybrid 自己的标题栏、收起式侧栏和壁纸。不会下载或打包扩展的第三方壁纸。
- [MIT License](./LICENSE)，保留来源版权声明。
