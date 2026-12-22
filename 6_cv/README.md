# 6_cv -- 计算机视觉实验

## 教学内容

本 Jupyter Notebook（`6_teach_cv.ipynb`，共 166 个 cell）覆盖四个实验，贯穿图像分类与回归任务，核心教学思路是对比**传统机器学习方法（像素展平）**与**卷积神经网络（CNN）**在图像任务上的性能差异。

另配一个单文件、离线可用的交互式教学演示 [`cv_animation.html`](cv_animation.html)，把图像张量、卷积、池化、网络张量流、平移对比、旋转回归、多模态房价和混淆矩阵做成可操作页面。

此外还有一个拓展实践 [`agent4video/`](agent4video/)：让多个 AI 编程助手用同一份 prompt 生成纯代码三维短片《云图》，详见下文「🎬 拓展任务：agent4video」一节。

### 四个实验

| 实验 | 数据集 | 任务类型 | 传统方法基线 | CNN 模型 |
|------|--------|---------|-------------|---------|
| 1 | CIFAR-10 | 10 分类 | 像素展平 + Logistic Regression | SimpleCNN |
| 2 | MNIST | 10 分类 | 像素展平 + Logistic Regression | SimpleMNISTCNN |
| 3 | Fashion-MNIST（旋转） | 回归（角度预测） | 像素展平 + Ridge 回归 | RotationCNN |
| 4 | House Prices and Images - SoCal | 回归（房价预测） | 纯图像 CNN 基线 | HousePriceCNN / MultiModalHouseCNN |

### 核心概念

- **图像张量**：PyTorch 中图像格式为 `[C, H, W]`（通道数、高度、宽度）
- **传统方法的局限**：将图像展平为一维向量（如 CIFAR-10 的 3072 维、MNIST 的 784 维），破坏了像素之间的空间结构，无法利用局部邻域信息
- **CNN 的优势**：通过卷积层保留二维空间结构，卷积核学习边缘、纹理等局部特征，池化层逐步降低空间尺寸，最终由全连接层完成分类或回归
- **分类 vs 回归**：分类输出离散类别（损失函数：CrossEntropyLoss，评估指标：准确率）；回归输出连续数值（损失函数：MSE/MAE，评估指标：R^2, MAE, RMSE）
- **多模态学习**：实验 4 演示了同时利用图像特征和结构化表格特征（bed, bath, sqft, n_citi）进行房价预测，更接近真实工业场景

### 教学流程

实验 1（CIFAR-10）作为主线详细展开，后续实验复用相同的模式：

1. **数据集介绍与加载** -- 下载数据集，了解图像尺寸、通道数、类别数
2. **数据探索（EDA）** -- 检查 batch 张量形状、可视化样本图像、查看类别分布
3. **传统基线方法** -- 像素展平 + 机器学习模型（Logistic Regression 或 Ridge 回归），建立性能对比基准
4. **CNN 模型定义** -- 定义自定义 CNN（含 Debug 版本用于打印张量流动），统计参数量
5. **前向传播张量检查** -- 用一个 batch 验证各层输入输出形状
6. **CNN 训练** -- CrossEntropyLoss 或 MSELoss + Adam 优化器 + Early Stopping
7. **训练过程可视化** -- Loss 曲线、准确率变化
8. **测试集评估** -- 整体准确率、分类报告、混淆矩阵（分类任务）；MAE / RMSE / R^2（回归任务）
9. **错误分析与可视化** -- 错误分类样本展示、卷积核可视化
10. **传统方法与 CNN 对比** -- 柱状图对比，总结核心差异
11. **模型应用** -- 加载保存的模型，对新图像进行推理

实验 4 在此基础上额外展示了：纯图像 CNN 的局限性 -> 引入结构化特征的必要性 -> 构建多模态模型（CNN 图像分支 + 全连接结构化特征分支 + 特征融合）。

### 实验规模与训练配置

为控制课堂运行时间，notebook 的四个实验只取部分数据；下表是代码中的实际设置：

| 实验 | 训练 / 测试样本 | 传统基线训练 / 测试 | CNN 参数量 | 最大轮数 | 损失 |
| --- | --- | --- | --- | --- | --- |
| CIFAR-10 分类 | 8,000 / 2,000 | 3,000 / 800 | SimpleCNN 268,650 | 30（patience=5） | CrossEntropyLoss |
| MNIST 分类 | 10,000 / 2,000 | 5,000 / 1,000 | SimpleMNISTCNN 206,922 | 30（patience=5） | CrossEntropyLoss |
| Fashion-MNIST 旋转回归 | 12,000 中取 9,600 / 2,400 | 3,000 / 800 | RotationCNN 205,761 | 50（patience=5） | MSELoss（角度 −45°～45°） |
| House Prices 回归 | 最多 5,000 条，按 8:2 划分 | 纯图像 CNN 基线 | HousePriceCNN 2,120,993 / MultiModalHouseCNN 2,121,393 | 50（patience=5） | MSELoss（log1p 房价） |

四个 CNN 均使用 Adam（lr=0.001），Early Stopping 的 patience=5：分类看测试准确率、回归看测试 MAE。notebook 实现里早停监控的是测试集指标，课堂上可以提醒学生更规范的做法是另留验证集来早停和选模型。实验 4 的图像输入为 128×128，结构化特征为 `bed`、`bath`、`sqft`、`n_citi`（经 StandardScaler 标准化）。

## 🔧 交互式 HTML 教学演示

本模块配了一个单文件、离线可用的交互式教学演示：**cv_animation.html**。

**打开方式**：双击文件，或用浏览器打开；不需要 Python，也不需要联网。

**8 个演示主题**：

| 章节 | 对应 notebook | 页面里能看到什么 |
| --- | --- | --- |
| **00 图像张量** | 实验 1（CIFAR-10）数据读取 | CIFAR-10 的 3×32×32 RGB 大图与 R/G/B 三通道拆图；悬停查看像素坐标、三通道展平下标与标准化值；「打乱像素」演示空间结构被破坏 |
| **01 卷积** | SimpleCNN 的 Conv2d | CIFAR-10 彩色图上，3×3×3 卷积核自动逐格滑过 R/G/B 三通道并输出 RGB 特征图；5 种核（垂直/水平边缘、均值模糊、锐化、浮雕）、RGB/R/G/B 显示通道切换、ReLU 开关、步长 1/2、填充 0/1；悬停任意输出格看三通道乘加和与单通道 3×3 输入窗口、乘积表；自动扫描可暂停 |
| **02 池化·感受野** | MaxPool2d(2,2) 与特征图形状 | CIFAR-10 RGB：Conv+ReLU 32×32×3 → 池化 16×16×3；自动扫描或点池化格，高亮 2×2 卷积窗口与 4×4 输入感受野；最大/平均池化切换；三通道各自的池化数值与最大值位置；SimpleCNN (CIFAR-10) 的形状与参数量表 |
| **03 CNN 张量流** | 各实验的 DebugCNN 打印 | 默认 CIFAR-10 SimpleCNN，另含 SimpleMNISTCNN、RotationCNN、HousePriceCNN、MultiModalHouseCNN 四个模型；自动逐层前向循环并带脉冲高亮；点击任意层可暂停查看输出形状、参数量与计算公式；参数量对数条形图 |
| **04 为什么卷积** | 展平 vs CNN | CIFAR-10 彩色图片左右平移 −4～4 像素并自动播放：展平模板余弦相似度随平移下降，三通道卷积最大响应保持稳定；权重共享与参数量对比（3,072→128 全连接 393,344 vs 3×3×3 卷积 448） |
| **05 旋转回归** | 实验 3 Fashion-MNIST | 旋转真实 Fashion-MNIST 服饰 −45°～45°；内嵌 Ridge 权重实时预测角度，显示绝对误差与测试 MAE/RMSE/R²；当前服饰预测曲线与测试集散点；对照分类→回归只需改最后一层 |
| **06 多模态房价** | 实验 4 House Prices | 合成房价数据上比较「只用图像分支 / 只用表格特征 / 图像 + 表格」的测试 R²；拖动 bed、bath、sqft、n_citi 与图像外观分实时看三种预测与真实期望价；MultiModalHouseCNN 的分支结构 |
| **07 混淆矩阵·自测** | 实验 2 的混淆矩阵与错误样本 | 真实 MNIST 上「像素展平 + 逻辑回归」的 10×10 混淆矩阵（样本数/行内比例切换）；点格子看数量、占比、召回率、精确率；最常混淆数字对；9 张错题的概率读数；6 道自测题 |

**操作**：

- 顶部标签或键盘 `1`–`8` 切换章节；地址栏 `#4` 可直接停在某一页
- 01 卷积页 / 02 池化页 / 03 张量流页 / 04 平移页进入后会**自动动态播放**，可随时点击按钮暂停/继续；悬停或点击仍可查看单个位置
- 01 卷积页：悬停输出特征图暂停并选格子；切换 RGB/R/G/B 通道可分别查看三张特征图
- 02 池化页：悬停/点击 16×16 池化格，联动高亮 2×2 卷积窗口和输入 4×4 感受野
- 03 张量流页：自动逐层高亮循环，点层暂停查看公式；继续用按钮恢复
- 05 旋转页：拖动角度滑杆或点 `自动旋转`；06 房价页：拖动 5 个滑杆

**数字口径**：

- 00–04 的图像全部使用 CIFAR-10 彩色测试样本（3×32×32 RGB，取自 `saved_models_cifar/test/` 的 32×32 缩略图）；卷积、池化、平移对比都在浏览器里实时计算（卷积核为教学用固定核），并自动播放。
- 03 的形状与参数量按 notebook 中的模型定义计算：SimpleCNN 268,650、SimpleMNISTCNN 206,922、RotationCNN 205,761、HousePriceCNN 2,120,993、MultiModalHouseCNN 2,121,393。
- 05 的 Ridge 权重由本页用 Fashion-MNIST 旋转子集复算（3,000 训练 / 800 测试，α = 1，角度 −45°～45°；MAE ≈ 11.2°、RMSE ≈ 14.9°、R² ≈ 0.662）；不是 notebook 的 RotationCNN 结果。
- 07 的混淆矩阵与错题来自本页复算的「像素展平 + 逻辑回归」（MNIST 训练 5,000 / 测试 1,000；准确率 88.9%）；notebook 的 CNN 训练结果未在本页运行。
- 06 是合成教学数据（150 训练 / 50 测试，外观分 + 4 个表格特征 → log 房价），用来演示多模态融合的直觉，不是 SoCal 房价实测。

---

## 🎬 拓展任务：agent4video（AI 编程助手 × 纯代码 3D 短片）

`agent4video/` 是在四个 notebook 实验之外的一个拓展实践：用同一份 [`prompt.md`](agent4video/prompt.md) 交给不同的 AI 编程助手，要求在不使用 AI 生图 / AI 视频模型、外部图片素材和现成音乐的前提下，以纯代码生成一部 60 秒、具有电影感的三维动画短片《云图》（Cloud Atlas）。

### 任务要求（prompt 摘要）

- **创作主题**：以大卫·米切尔小说《云图》为灵感，围绕生命之间的联系、自由意志、命运、善意的传递，以及个体行为对未来的影响展开，整体追求史诗感、宿命感、孤独感与人文主义精神。
- **叙事结构**：采用小说式嵌套结构 `A → B → C → D → E → F → E → D → C → B → A`——太平洋帆船 → 作曲家与钢琴 → 黑胶唱片 → 养老院走廊 → 新首尔 → 后末日天文台 → 原路返回。
- **技术栈**：Three.js 构建三维场景、模型与摄影机运动；C++ 编写高性能 CPU 离线渲染器；Python + NumPy 完成物理模拟与音频合成；OpenCV + FFmpeg 完成后期。针对 Apple Silicon M2 优化，多线程 / SIMD / 分区光栅化，不使用 GPU 与远程服务器。
- **视觉风格**：真实三维空间与透视、自然光照与柔和阴影、物理材质与环境反射、大气散射、电影级景深与运动模糊、胶片颗粒与辉光等。

### 各组提交

| 参与模型 / 助手 | 提交内容 | 技术要点 |
|------|------|------|
| `antigravity+gemini4carbon-high` | `cloud_atlas_source.zip` | Three.js 场景 + C++20 BVH 光线追踪离线渲染器 + NumPy 频谱海洋与配乐；60 秒、2560×1088 @ 24fps |
| `codex+gpt6.3astral-high` | `CloudAtlas-Cinema-Source.zip`（《云图·余音》） | Three.js r170 + Python 海浪/配乐 + C++ CPU 分区光栅化；2560×1088 @ 24fps，11 个镜头 |
| `doubao+doubao2.1lite-high` | `cloud_atlas_film/` 完整源码 + `cloud_atlas.mp4` 成片 | C++17 CPU 软件光栅器 + Python/NumPy 配乐 + PIL 字幕 + FFmpeg 封装；60 秒、1280×544 @ 24fps；目前仓库内唯一带最终成片的版本 |
| `dsh+deepseek v4.1flash(1215)-high` | `cloud_atlas_source.zip` | Three.js r170 + NumPy/SciPy FFT 海洋 + C++17 分块延迟光栅化 G-buffer + 原创配乐；60 秒、2560×1088 @ 24fps |

### 查看与复现

- 所有成片视频的汇总链接见 [`agent4video/README.md`](agent4video/README.md)。
- `doubao+doubao2.1lite-high/cloud_atlas_film/` 直接包含源码与成片 `cloud_atlas.mp4`，可直接播放；复现步骤见其 [README](agent4video/doubao+doubao2.1lite-high/cloud_atlas_film/README.md)：
  1. `bash build.sh` 编译 C++ 渲染器
  2. `./renderer range 0 1439 frames/raw.rgb` 渲染 1440 帧（中间帧约 3GB）
  3. `python3 audio/make_score.py` 合成 48kHz 立体声配乐
  4. `python3 post/compose.py` 叠加字幕并封装 MP4
- 其余三组为源码压缩包，解压后按各自 ZIP 内的 README 安装依赖并渲染；完整渲染需要较大的临时磁盘空间（中间帧可达数 GB）。
- 此拓展不属于 notebook 的四个基础实验，不要求课堂必做，可作为课程设计或课后挑战。

---

## 环境要求

```bash
conda activate teach
pip install torch torchvision numpy pandas matplotlib scikit-learn tqdm pillow kagglehub streamlit
```

| 库 | 用途 |
|----|------|
| `torch` / `torchvision` | CNN 构建、CIFAR-10 / MNIST / Fashion-MNIST 数据集加载 |
| `kagglehub` | 下载 House Prices and Images - SoCal 房价数据集 |
| `sklearn` | 传统方法（Logistic Regression、Ridge 回归）、评估指标 |
| `PIL` | 图像读取与预处理 |
| `streamlit` | 运行配套的交互式图像分类演示应用（可选） |

> **首次运行需下载数据集**：CIFAR-10 / MNIST / Fashion-MNIST 由 `torchvision` 自动下载；房价数据集通过 `kagglehub` 从 Kaggle 下载。

## 运行说明

1. 打开 `6_teach_cv.ipynb`
2. 选择 Kernel -> **teach**
3. 首次运行需要下载数据集，请保持网络畅通

## 设备支持

Notebook 中自动检测设备的优先级为：

```python
device = torch.device(
    "mps" if torch.backends.mps.is_available()      # Apple Silicon GPU
    else "cuda" if torch.cuda.is_available()         # NVIDIA GPU
    else "cpu"                                        # 回退到 CPU
)
```

MPS（Apple Silicon GPU）、CUDA（NVIDIA GPU）和 CPU 均可运行。无 GPU 时训练速度较慢，但不影响功能。

## 注意事项

- **数据集下载**：`torchvision` 首次运行时会自动下载 CIFAR-10 / MNIST / Fashion-MNIST。房价数据集需通过 `kagglehub` 下载，需要 Kaggle 账号认证。
- **训练时间**：分类 CNN 最多训练 30 个 epoch、回归 CNN 最多 50 个 epoch，并设置了 patience=5 的早停；课堂演示可根据机器速度在 notebook 中调小 `num_epochs`。
- **Early Stopping**：所有 CNN 训练均配置了早停机制（patience=5），训练结束后自动恢复记录的最佳模型参数；注意 notebook 目前监控的是测试集指标（见上文「实验规模与训练配置」）。
- **过拟合观察**：对比训练集和测试集的准确率曲线 -- 如果训练准确率远高于测试准确率，可能出现过拟合，这是课堂讲解的重要案例。
- **模型保存**：CIFAR-10 和 MNIST 的 CNN 模型分别保存到 `saved_models_cifar/` 和 `saved_models_mnist/` 目录。

## 配套应用（Streamlit）

`notebook` 训练完成后会生成模型权重（`.pth` 文件，已被 `.gitignore` 忽略，不随仓库分发）。在对应模型目录下运行配套的 Streamlit 应用即可上传图片做推理演示：

```bash
# CIFAR-10 图像分类（需要 saved_models_cifar/cifar10_simple_cnn.pth）
cd saved_models_cifar
streamlit run app_cifar.py

# MNIST 手写数字分类（需要 saved_models_mnist/mnist_simple_cnn.pth）
cd saved_models_mnist
streamlit run app_mnist.py
```

两个 `test/` 子目录内各放了 6 张示例图片，可直接上传体验；两个脚本都从当前工作目录读取对应的 `.pth` 文件，请保持上述 `cd` 顺序或自行调整路径。

## 目录结构

```
6_cv/
├── 6_teach_cv.ipynb                 ← 主 notebook（四个实验，166 cell）
├── README.md                        ← 本文件
├── cv_animation.html                ← 交互式教学演示（8 章，离线单文件）
├── agent4video/                     ← 拓展任务：AI 编程助手纯代码 3D 短片《云图》
├── data/                            ← 占位目录（运行后放下载的数据集）
├── saved_models/                    ← 占位目录（早期实验用）
├── saved_models_cifar/              ← CIFAR-10 应用 app_cifar.py + test/ 示例图（权重本地生成）
├── saved_models_mnist/              ← MNIST 应用 app_mnist.py + test/ 示例图（权重本地生成）
└── saved_models_house/              ← 占位目录（房价实验用）
```
