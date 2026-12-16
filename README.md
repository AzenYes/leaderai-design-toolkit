# LeaderAI 设计工具包

面向建筑、室内、景观和产品设计的 AI Skills 集合。每个 Skill 都可以单独安装。

**仅限非商业学习与研究免费使用。** 用于客户项目、企业生产或其他商业活动前，须付费取得书面许可。[查看许可全文](LICENSE) · [申请商业授权](#商业授权)

> **[LeaderAI 立得 AI](https://www.leaderai.top/)｜一站式 AI 工具聚合平台**
>
> 从探索设计风格到预演运镜，图像生成、视频生成和大语言模型（LLM）都能在这里使用。部分模型通过优惠渠道**低至官方原价的 1 折**。[查看模型与优惠 →](https://www.leaderai.top/)
>
> [![访问 LeaderAI 立得设计应用网，查看智能生图、精模渲染和漫游视频等工具](assets/leaderai-home.webp)](https://www.leaderai.top/)

## [Lead-电影级可视化](skills/lead-cinematic-visualization/SKILL.md)

从三维模型或视口截图出发，选择视觉参考、确定机位与光线，制作写实效果图或镜头动画。已有渲染图时，也可以只做画面诊断。

| 你手上的材料 | 可以让 Agent 做什么 |
| --- | --- |
| 模型或视口截图 | 展示候选机位，找出适合当前设计的视觉参考，说明构图和用光的差异 |
| 三维模型和贴图 | 保留原设计，试渲并检查材质与光影，逐步完成单张效果图、组图或漫游动画 |
| 已有渲染图 | 找出画面显假的具体原因，按影响大小给出修改建议 |

制作成片需要可用的建模、渲染或视频工具。只有截图时可以先分析构图和风格。独立质量审核需要 Agent 支持调用子 Agent。

## 安装

1. [下载仓库 ZIP](https://github.com/AzenYes/leaderai-design-toolkit/archive/refs/heads/main.zip) 并解压，或运行 `git clone https://github.com/AzenYes/leaderai-design-toolkit.git`。
2. 将 [`skills/lead-cinematic-visualization/`](skills/lead-cinematic-visualization/) 整个文件夹复制到 Agent 的 Skills 目录，保留目录名、`agents/`、`references/` 和 `LICENSE`。
3. 让 Agent 重新加载 Skills，附上模型、截图或渲染图，说明这次想完成的任务。

例如，给 Agent 一张自己练习时做的室内渲染图，可以这样提问：

> 请用 $lead-cinematic-visualization 看看这张客厅效果图。窗外很亮，但室内看起来像没有光源。请找出最影响真实感的三个问题，标明画面位置，告诉我先改什么、怎么验证。先不用重新渲染。

## 商业授权

请[提交商业授权申请](https://github.com/AzenYes/leaderai-design-toolkit/issues/new?title=%5B商业授权%5D%20)，说明需要的 Skill、使用场景、使用人数和预计期限。Issue 公开可见，请勿提交客户资料、私人联系方式或未公开的设计文件。

授权费用与范围由双方另行约定。请在付款并取得书面许可后开始商业使用。完整条款见 [LICENSE](LICENSE)。
