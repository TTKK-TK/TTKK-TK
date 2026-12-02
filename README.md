<img src="./assets/profile-banner.jpg" alt="《利兹与青鸟》：霙与希美走过学校走廊" width="100%">

# TTKK-TK · 作品集

**[打开个人网站](https://ttkk-tk.github.io/) · [English portfolio](https://ttkk-tk.github.io/en/)**。网站收录了八件浏览器工具。第一次来，可以在七个节点的[路由实验](https://ttkk-tk.github.io/routes/?off=EG%2CFG)里恢复 E–G，看 A 到 G 怎样重新连通。想看实现，可以[读五种语言的源码和测试](https://ttkk-tk.github.io/code/)。

<sub><img src="./assets/shelf.svg" width="11" height="13" alt=""> Shelf 66–76</sub>

要把作品发给别人，可以[挑几件做成带二维码的清单](https://ttkk-tk.github.io/show/)，或[下载一页作品介绍](https://ttkk-tk.github.io/brief/)。[整站离线版](https://ttkk-tk.github.io/download/studio/)包含个人网站和八个工具。只需要工具时，也可以[下载 Windows x64 工具合集](https://github.com/TTKK-TK/TTKK-TK.github.io/releases/latest/download/TTKK-Portfolio-windows-x64.zip)，完整解压后双击 `Portfolio.exe`。[工具合集的其他系统版本](https://github.com/TTKK-TK/TTKK-TK.github.io/releases/latest)

| 作品 | 可以亲手验证什么 | 入口 |
| --- | --- | --- |
| **课表修复台 · SlotMosaic** | 一间教室临时关闭，最少要挪几场课？对照 16 场活动的前后课表，验证最优解，还能导出日历。 | [试着修课表](https://ttkk-tk.github.io/SlotMosaic/) · [源码](https://github.com/TTKK-TK/SlotMosaic) |
| **声音频谱编辑台 · ToneWeft** | 在原创短曲《铜阶》里找到一声 1500 Hz 的尖响，切换 A、B 听它降低 30 dB 后的差别。 | [对照试听](https://ttkk-tk.github.io/ToneWeft/) · [源码](https://github.com/TTKK-TK/ToneWeft) |
| **镜头图谱 · FrameQuarry** | 在 13 秒原创影片上找出 3 个硬切，精调后导出 PNG 分镜表或剪辑时间线。 | [打开工作台](https://ttkk-tk.github.io/FrameQuarry/) · [源码](https://github.com/TTKK-TK/FrameQuarry) |
| **分支实验台 · BranchGlass** | 同一行被两个分支改成不同内容。亲手解一次冲突，看新提交怎样连回两个父节点。 | [动手练习](https://ttkk-tk.github.io/BranchGlass/) · [源码](https://github.com/TTKK-TK/BranchGlass) |
| **性能轨迹对照台 · TraceTrellis** | 对照同一批合成读数的两次真实运行，找出时间花在哪个线程、哪段操作。 | [查看火焰图](https://ttkk-tk.github.io/TraceTrellis/) · [源码](https://github.com/TTKK-TK/TraceTrellis) |
| **Word 文档对照 · FolioDelta** | 在两份活动安排中找出时间、表格和公式分母的变化，下载可以断网查阅的报告。 | [查看示例报告](https://ttkk-tk.github.io/FolioDelta/report.html) · [源码](https://github.com/TTKK-TK/FolioDelta) |
| **排队实验室 · QueueWeave** | 给同一批工单换排队顺序和柜台数，拖动时间轴看队伍如何变化，再用 30 轮配对实验比较等待时间。 | [试着排一次队](https://ttkk-tk.github.io/QueueWeave/) · [源码](https://github.com/TTKK-TK/QueueWeave) |
| **流域地形台 · BasinSketch** | 把地形图上的一格挖低，看看水会流到哪个出口。可以旋转地形、沿水路读高程，也能导出河网坐标。 | [打开地形图](https://ttkk-tk.github.io/BasinSketch/) · [源码](https://github.com/TTKK-TK/BasinSketch) |

### 想看实现

- SlotMosaic 的维修样例里，光学校准室只关闭一节，16 场活动中却至少要挪 3 场。可以对照调整前后的课表，再用另一个求解器重算。[查看课表和复算方法](https://github.com/TTKK-TK/SlotMosaic/blob/8d1b570dbed819f607910326279f6351d3dcd7a8/docs/SCENARIOS.md)
- ToneWeft 用[独立的音频解码和频率测量](https://github.com/TTKK-TK/ToneWeft/blob/main/docs/CLI.md)核验导出的 WAV，文档给出了左右声道的结果与测量窗口。
- FrameQuarry 用[有标注的样片](https://github.com/TTKK-TK/FrameQuarry/blob/main/docs/BENCHMARK.md)检查检出、漏检和时间误差。
- BranchGlass 的[模型测试](https://github.com/TTKK-TK/BranchGlass/blob/main/tests/git.test.mjs)会新建临时 Git 仓库，逐步核对真实的暂存区和合并结果。
- TraceTrellis 的[样例生成器](https://github.com/TTKK-TK/TraceTrellis/blob/main/tools/make-demo.mjs)在计时后逐项核对两种实现的输出。
- FolioDelta 的[Word 读取说明](https://github.com/TTKK-TK/FolioDelta/blob/main/docs/READING.md)写明了原生修订、公式和表格怎样处理，以及哪些格式需要人工核对。
- QueueWeave 用[独立的 SimPy 模型](https://github.com/TTKK-TK/QueueWeave/blob/main/docs/VALIDATION.md)逐人核对 1,579 张模拟工单的处理结果。
- BasinSketch 的[C 内核测试](https://github.com/TTKK-TK/BasinSketch/blob/main/tests/core_test.c)用另一种算法重算 450 张小地形，逐格核对溢流高度、汇流和出口。

八篇项目手记也做成了电子书，插图和两段声音都随书保存。[下载中文 EPUB](https://ttkk-tk.github.io/pocket/books/TTKK-TK-notes-zh.epub) · [Download the English EPUB](https://ttkk-tk.github.io/pocket/books/TTKK-TK-notes-en.epub)

这些作品使用 AI 辅助开发。示例素材来自各项目自带的生成器，测量值和可复现的条件写在对应仓库里。

<sub>横幅：[《利兹与青鸟》](https://liz-bluebird.com/)正片画面，保留原画，仅裁切。</sub>
