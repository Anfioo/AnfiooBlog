---
title: 用 PlotNeuralNet 绘制卷积网络结构图
published: 2026-12-16
description: 用两层卷积和一次池化演示如何标注分辨率与通道数，再用 Python 生成 TikZ 代码，在 Windows 上编译成 PDF。
tags: [PlotNeuralNet, 卷积神经网络, 深度学习, Python, TikZ, LaTeX, MiKTeX, 科研绘图]
category: 人工智能
series: 神经网络结构绘图
seriesOrder: 1
draft: false
---

假设第一层卷积输出 32 张 64 × 64 的特征图，经过一次池化，第二层卷积输出 64 张 32 × 32 的特征图。画第二个卷积块时，应该把它画大还是画小？

这取决于你想让读者从哪个方向看出变化。可以把正面画小，表示空间分辨率降低；同时把侧面画厚，表示通道增多。至于分辨率和通道数的准确值，要另写成标注。**PlotNeuralNet 不会根据方块的几何尺寸推算张量形状，也不会替你检查网络结构。**

## 先分清两步输出

在 Windows 上，Python 负责把绘图描述写成包含 TikZ 指令的 `.tex` 文件。接下来，在 TeXworks 中打开这个文件，调用 MiKTeX 提供的排版引擎，才会得到 PDF。第一步成功，只能说明 Python 完成了文本生成。

- **Python 3**：如果用编辑器运行示例，先[核对 Python 解释器](/posts/python/windows-interpreter/)，再检查运行时的工作目录。
- **MiKTeX 与 TeXworks**：从 [MiKTeX 官网](https://miktex.org/download)获取发行版，安装后在 MiKTeX Console 中检查更新。确认能打开 TeXworks，并能在排版引擎列表中找到 `pdfLaTeX`。
- **PlotNeuralNet**：从[上游仓库](https://github.com/HarisIqbal88/PlotNeuralNet)另行取得完整工程，保留目录结构。可以使用仓库提供的压缩包，不必为此安装 Git Bash。本文不附工程或示例图片。

## 从同一版本的示例开始

历史教程提到 `pyexamples/test_simpl.py` 和 `pyexamples/unet.py`。前者适合观察单个节点，后者适合研究重复模块和跨层连接。历史文件名不是固定接口：若所用版本没有同名文件，先查该版本 README 中的最小示例，再对照同一版本的函数定义，不要把不同提交的示例和库文件拼在一起。

| 工程内的位置 | 需要核对的内容 |
| --- | --- |
| `pyexamples/` | 示例怎样导入模块、组织 `arch`、指定输出文件名 |
| `pycore/tikzeng.py` | 节点与连线函数的参数名、顺序，以及生成的 TikZ 片段 |
| `pycore/blocks.py` | 组合模块返回哪些片段，内部节点如何命名 |
| `layers/` | TeX 端用于绘制盒子、球体等形状的样式文件 |

建议先在 `pyexamples/` 里另取一个文件名，例如 `small_cnn.py`，按同版示例设置导入，并将 Python 的工作目录设为 `pyexamples/`。这样，旧示例中用于查找 `pycore` 的相对路径 `..` 指向工程根目录。

还有一个容易混淆的 `..`：在常见的 `to_head('..')` 写法中，它用于构造 TeX 导入 `layers/` 的路径，**不决定 `.tex` 写到哪里**。将生成文件留在 `pyexamples/`，编译时也从这里解析相对路径，可以少处理一次路径转换。

## 把三层网络写进 arch

先列出预期结果。假设两次卷积都使用 3 × 3 卷积核、步幅 1、填充 1，池化窗口为 2 × 2、步幅 2、无填充。输入空间尺寸为 64 × 64，忽略批次维度。

| 节点名 | 操作 | 输出（高 × 宽 × 通道） | 建议画法 |
| --- | --- | --- | --- |
| `convA` | 卷积，32 个输出通道 | 64 × 64 × 32 | 放在原点，作为尺寸基准 |
| `poolA` | 最大池化 | 32 × 32 × 32 | 正面缩小，保留通道数 |
| `convB` | 卷积，64 个输出通道 | 32 × 32 × 64 | 正面与池化输出相同，侧面加厚 |

`arch` 是按顺序交给生成器的绘图片段列表。按下面的顺序组织，后面的连线就能引用已经定义的节点。

1. **写文档开头。** 依次放入 `to_head('..')`、`to_cor()` 和 `to_begin()`，分别准备导言、配色和绘图环境。
2. **放第一个卷积块。** 用 `to_Conv` 创建 `convA`，将 `to` 和 `offset` 都设为 `"(0,0,0)"`。在采用 `s_filer`、`n_filer` 这组参数名的版本中，分别填 `64` 和 `32`。
3. **放池化块并连线。** 用 `to_Pool` 创建 `poolA`，以 `to="(convA-east)"` 选择前一块的右侧锚点，再用 `offset="(1,0,0)"` 留出箭头空间。随后加入 `to_connection("convA", "poolA")`。
4. **放第二个卷积块。** 用 `to_Conv` 创建 `convB`，以 `"(poolA-east)"` 为定位基准，向右留出间距。空间尺寸标 `32`，通道数标 `64`。再加入 `to_connection("poolA", "convB")`。
5. **收尾并输出。** 列表最后放 `to_end()`。在列表之外调用 `to_generate(arch, "small_cnn.tex")`，把片段写入指定文件。

这里有两套独立的关系：`to` 和 `offset` 决定节点放在哪儿，`to_connection` 决定箭头从哪儿指向哪儿。把 `convB` 移到 `poolA` 右侧，并不会自动添加连线。反过来，箭头连对了，也不能保证两个盒子之间留有空隙。

### 组合模块前为什么有星号？

单个节点函数通常返回一个字符串，组合模块则可能返回包含多个字符串的列表。假设 `parts` 是由两个绘图片段组成的列表，写成 `[开头, parts, 结尾]` 时，中间仍是一个嵌套列表；写成 `[开头, *parts, 结尾]` 时，两个片段才会依次进入外层列表。

因此，示例在 `arch` 中写 `*block_2ConvPool(...)`，用的是 **Python 列表中的可迭代对象展开**，并非把函数声明成位置参数。是否需要展开取决于返回值：对单个字符串使用星号会把它拆成字符。使用组合模块时，还要按同版示例从 `pycore.blocks` 导入所需函数。

## 函数与参数速查

以下名称用于对照历史示例，具体版本支持哪些函数、各自接受哪些关键字，以同版源码为准。

| 函数 | 图中用途 |
| --- | --- |
| `to_input` | 放置外部输入图像；不展示样图时可以省略 |
| `to_Conv`、`to_ConvConvRelu` | 绘制单个卷积块，或用分段盒子表现连续卷积与激活 |
| `to_Pool`、`to_UnPool` | 分别表示池化和反池化；后者不是再做一次下采样 |
| `to_ConvRes`、`to_Sum` | 表示残差相关卷积块和求和节点；分支的来源仍要用连线说明 |
| `to_ConvSoftMax`、`to_SoftMax` | 表示带 Softmax 的卷积输出或独立的 Softmax 节点 |
| `to_connection`、`to_skip` | 绘制普通有向连接或跨层连接；跳连不会删除中间层 |
| `block_2ConvPool`、`block_Unconv`、`block_Res` | 复用双卷积与池化、解码端上采样与卷积、残差结构等成组片段 |

| 参数示例 | 含义 | 调整时注意 |
| --- | --- | --- |
| `name="convA"` | 内部标识，用于引用锚点和连线 | 保持唯一；需要显示的文字另填 `caption` |
| `caption="Conv A"` | 读者看到的标题 | 文字会进入 TeX，注意下划线、百分号等特殊字符 |
| `s_filer=64` | 常见卷积绘图函数中的空间尺寸标注 | 本例用一个数表示正方形边长，不是卷积核大小 |
| `n_filer=32` | 单个卷积块的通道数标注 | 多段盒子中的 `(32, 64)` 可分别标注两段，不能一概解释为输入、输出通道对 |
| `to="(poolA-east)"` | 选用已有节点的右侧锚点 | 也可传坐标；不一定以列表上一项为基准 |
| `offset="(1,0,0)"` | 相对 `to` 的三维位移 | 横排时先调第一个分量，为箭头留白 |
| `width=3` 或 `width=(2, 3)` | 盒子厚度或各段厚度 | 多段形式只用于支持它的函数；不改变通道数 |
| `height=24`、`depth=24` | 盒子的高度和纵深，控制特征图面的视觉大小 | 不改变分辨率、步幅或参数量 |
| `radius=2`、`opacity=0.6` | 支持这些参数的节点的半径和不透明度 | 用于调整外观，不影响求和等运算的含义 |

## 在 TeXworks 中编译并检查 PDF

先用 Python 运行自己的 `small_cnn.py`，确认 `pyexamples/` 下出现或更新了 `small_cnn.tex`。用 TeXworks 打开这个 **TeX 文件**，选择 `pdfLaTeX`，点击排版按钮。若 MiKTeX 提示缺少宏包，核对包名后通过 MiKTeX 安装，再重新排版。

预览时先沿箭头读一遍：从 `convA` 到 `poolA`，再到 `convB`，应有两条方向一致的连接。随后核对数字：空间尺寸只在池化处减半，通道数只在第二次卷积处从 32 变为 64。最后再看标题是否重叠、箭头是否被盒子遮住。若数字正确但图面拥挤，优先调 `offset` 和盒子尺寸，不要改通道标注来迁就版面。

| 现象 | 先检查什么 |
| --- | --- |
| Python 报找不到 `pycore` | 检查工作目录和模块搜索路径是否指向含有 `pycore/` 的工程根目录 |
| 提示不接受某个关键字 | 对照本地函数签名，尤其留意历史拼写 `s_filer`、`n_filer`，不要自行改成 `filter` |
| 生成阶段提示需要字符串却收到列表 | 检查组合模块返回的列表有没有在 `arch` 中展开 |
| TeX 报找不到文件 | 若缺的是工程内的 `layers/` 文件，检查相对路径；若缺的是发行版宏包，再查 MiKTeX Console |
| TikZ 报锚点不存在 | 检查节点是否已定义、大小写是否一致，以及组合模块实际生成的名称 |
| 修改后 PDF 没变化 | 先确认 Python 重写了当前打开的 `.tex`，再看排版日志中的第一条错误，避免误看上次成功生成的 PDF |

把 Python 中的 `arch` 留作修改入口。直接在 `.tex` 里试调布局后，记得将改动写回 Python，否则下次生成时就会覆盖手工调整。

## 参考与版本核对

- [PlotNeuralNet 上游仓库](https://github.com/HarisIqbal88/PlotNeuralNet)：从同一提交查看 README、`pyexamples/` 和 `pycore/`，核对示例与函数签名。
- [MiKTeX 官方文档](https://docs.miktex.org/)与 [TeXworks 项目页](https://www.tug.org/texworks/)：安装、宏包管理和排版工具说明。
- [Python 语言参考：列表、集合和字典显示式](https://docs.python.org/zh-cn/3/reference/expressions.html#displays-for-lists-sets-and-dictionaries)：列表中星号展开的语义。
- [《PlotNeuralNet 简单教程》](https://blog.csdn.net/qq_41605934/article/details/118423571)：历史 Windows 工作流及示例名称出处。
