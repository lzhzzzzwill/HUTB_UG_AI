# 🤖 人工智能导论本科教学实验课程

本仓库是一套完整的**人工智能导论本科教学实验**，覆盖状态空间搜索、搜索算法、遗传算法与粒子群优化、机器学习、神经网络、计算机视觉、语音识别、自然语言处理共 8 个教学模块。每个模块都有独立的 Jupyter Notebook 和 README；其中 6 个模块还配有单文件、离线可用的交互式 HTML 教学演示，可以直接在浏览器里打开，不需要 Python 环境。

> 配套使用指南（飞书文档）：[HUTB人工智能导论本科教学实验 — 使用指南](https://zcny2hyusvg5.feishu.cn/wiki/IbrqwAI3QieTZykBvOWcIjN6nRf)

## 📚 模块一览

| 模块 | 内容 | 核心技术 | 交互演示 |
|------|------|---------|---------|
| [1_kr](1_kr/) | 15 数码可解性、猴子与香蕉、修道士和野人 | 状态空间、逆序数、奇偶类、BFS | `kr_animation.html`、`parity/` 十五数码奇偶台 |
| [2_search](2_search/) | 8 数码难题的搜索算法 | BFS、DFS、A*、曼哈顿距离 | `search_animation.html`、`frontier-bench/` 边界台 |
| [3_ci](3_ci/) | 遗传算法（Iris 特征选择）+ 粒子群优化（Wine 特征选择） | GA、PSO、KNN 五折交叉验证 | `ci_animation.html`、`genetic-algorithm/` 育种机、`particle-swarm/` 搜索绘图台 |
| [4_ml](4_ml/) | 线性回归与正则化、KNN 分类、PSO 超参数优化 | 梯度下降、多项式回归、Ridge/LASSO、交叉验证 | `ml_animation.html` |
| [5_nn](5_nn/) | 红葡萄酒品鉴评分回归：手写反向传播 → NumPy / scikit-learn / PyTorch，选做混凝土抗压强度 | 前向/反向传播、学习率、全批量梯度下降、回归评估 | `nn_regression_lab.html` 回归实验室、`nn_animation.html` 概念动画 |
| [6_cv](6_cv/) | CIFAR-10 / MNIST 分类、Fashion-MNIST 旋转角度回归、多模态房价预测；拓展任务 `agent4video/` | 像素展平基线 vs CNN、卷积/池化、多模态融合、混淆矩阵 | `cv_animation.html` |
| [7_asr](7_asr/) | 语音信号处理与情绪识别、普通话/方言识别 | STFT、Mel 频谱、MFCC、SVM（RBF） | 暂无 HTML（notebook 内录音与音频播放） |
| [8_nlp](8_nlp/) | BERT 中文情感分类 + GPT/LLM 文本生成（两个 notebook）+ Streamlit 应用 | TF-IDF 基线、Tokenizer、Attention、因果注意力、自回归生成 | `app.py`（Streamlit，训练后使用） |

每个模块的详细教学内容见对应目录下的 `README.md`。

## ✨ 交互式 HTML 教学演示

所有 HTML 均为单文件、离线、零依赖：在 GitHub 仓库中下载到本地后双击即可用浏览器打开，不需要联网，也不需要安装 Python。**浅色版**适合投影仪更亮的教室，**深色版**适合暗光环境；页面中的交互计算在浏览器内实时完成。

| 模块 | 演示文件 | 能做什么 |
|------|---------|---------|
| 1_kr | [kr_animation.html](1_kr/kr_animation.html) | 5 个经典案例：15 数码奇偶判定、猴子与香蕉、修道士和野人、鸟类语义网络、家族关系推理 |
| 1_kr | [parity/shiwu-shuma.html](1_kr/parity/shiwu-shuma.html) | **十五数码奇偶台**：表盘（逆序数）、计数窗（空格行）、奇偶类旋钮 |
| 2_search | [search_animation.html](2_search/search_animation.html) | 6 个主题：可解性、八数码 BFS/DFS/A*、算法对比、栅格寻路、GA TSP、教学提纲 |
| 2_search | [frontier-bench/frontier-bench.html](2_search/frontier-bench/frontier-bench.html)（[浅色版](2_search/frontier-bench/frontier-bench-light.html)） | **边界台**：料台（Open List）、切断机、料仓、A*/BFS/DFS 规则旋钮 |
| 3_ci | [ci_animation.html](3_ci/ci_animation.html) | 5 个主题：GA·Iris、PSO·Wine、三维 PSO 曲面、数据分布与 PCA、资料 |
| 3_ci | [genetic-algorithm/index.html](3_ci/genetic-algorithm/index.html)（[浅色版](3_ci/genetic-algorithm/index-light.html)） | **育种机**：基因条、测量头/棘轮/表盘、传送梭单点交叉、冲头变异、记录仪纸带 |
| 3_ci | [particle-swarm/particle-swarm.html](3_ci/particle-swarm/particle-swarm.html)（[浅色版](3_ci/particle-swarm/particle-swarm-light.html)） | **搜索绘图台**：等高线地形、粒子滑块、灯塔 gBest、惯性权重 ω 拖动 |
| 4_ml | [ml_animation.html](4_ml/ml_animation.html) | 6 个主题：梯度下降、多项式拟合、Ridge/LASSO、KNN、五折 CV + PSO、资料 |
| 5_nn | [nn_regression_lab.html](5_nn/nn_regression_lab.html) | 9 页回归实验室：红酒评分预测、前向传播、损失与反向、学习率、训练动态、超参数网格、三种实现、混凝土选做、酒精度扫描与自测 |
| 5_nn | [nn_animation.html](5_nn/nn_animation.html) | 8 节概念动画：感知器·激活、前向·反向、卷积网络、图网络、RNN·LSTM、Transformer、小结自测 |
| 6_cv | [cv_animation.html](6_cv/cv_animation.html) | 8 章：图像张量、卷积、池化·感受野、CNN 张量流、为什么卷积、旋转回归、多模态房价、混淆矩阵·自测 |

> 历史兼容文件：`2_search/` 根目录的 `frontier-bench*.html`、`preview-*.png` 与 `figure/`，以及 `3_ci/ga-bench/`、`ga-bench.zip` 为早期版本/副本，保留用于旧链接；当前版本分别位于 `2_search/frontier-bench/` 与 `3_ci/genetic-algorithm/`、`3_ci/particle-swarm/`。

## 🛠 环境配置（必读）

### 推荐方案：VSCode + Conda

```
VSCode（编写/运行代码）+ Conda（管理 Python 环境）
```

### 第 1 步：安装 Miniconda（或 Anaconda）

从官网下载安装：[https://docs.conda.io/miniconda.html](https://docs.conda.io/miniconda.html)

安装后在终端验证：

```bash
conda --version
```

### 第 2 步：创建统一环境

所有模块共享一个 conda 环境，避免重复安装：

```bash
conda create -n teach python=3.10 -y
conda activate teach
```

### 第 3 步：安装依赖

建议在 `teach` 环境中执行以下命令：

```bash
# 基础科学计算与 Jupyter
pip install numpy pandas matplotlib scikit-learn ipykernel jupyter

# 深度学习（CPU 版，所有平台通用；有 NVIDIA GPU / Apple Silicon 可按 pytorch.org 选择对应轮子）
pip install torch torchvision torchaudio

# NLP 与语音
pip install transformers datasets huggingface_hub librosa sounddevice scipy

# 视觉数据集与配套应用（6_cv / 8_nlp）
pip install tqdm pillow kagglehub streamlit

# Jupyter 内核
python -m ipykernel install --user --name teach --display-name "teach"
```

> 只想看交互演示时，不需要安装以上任何依赖：直接双击对应 `.html` 文件即可。

**国内用户加速**（可选，在 pip install 后加 `-i` 参数）：

```bash
pip install numpy pandas -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 第 4 步：在 VSCode 中打开

然后在 VSCode 中打开任意 `.ipynb` 文件 → 右上角选择 Kernel → **teach**。

> 💡 **提示**：如果 Kernel 列表中没有 "teach"，请重启 VSCode 或在命令面板（Cmd+Shift+P）中运行 `Python: Select Interpreter` 选择 teach 环境。

## 🔧 各模块特殊依赖

| 模块 | 额外依赖 | 说明 |
|------|---------|------|
| 1_kr | 无 | 纯 Python 标准库实现 |
| 2_search | 无 | 纯 Python 标准库实现（`collections`、`heapq`） |
| 3_ci | numpy, pandas, matplotlib, scikit-learn | GA / PSO 特征选择与可视化 |
| 4_ml | numpy, pandas, matplotlib, scikit-learn | 线性回归、KNN、PSO 超参数优化 |
| 5_nn | numpy, pandas, matplotlib, scikit-learn, torch | 红酒回归数据随仓库提供；`build_html_data.py` 重算实验室数据也需要 torch |
| 6_cv | torch, torchvision, numpy, pandas, matplotlib, scikit-learn, tqdm, pillow, kagglehub | 首次运行下载 CIFAR-10 / MNIST / Fashion-MNIST 与 Kaggle 房价数据集；`streamlit` 可选（配套应用） |
| 7_asr | librosa, sounddevice, scipy, scikit-learn | 需要麦克风权限；运行时生成录音与特征数据 |
| 8_nlp | torch, transformers, datasets, huggingface_hub, scikit-learn, tqdm, requests；streamlit（可选） | 首次运行下载 `bert-base-chinese`、`uer/gpt2-chinese-cluecorpussmall` 与 ChnSentiCorp；大权重文件不入库 |

## 📝 教学操作建议

1. **按顺序学习**：建议从 1_kr → 8_nlp 按编号顺序学习，难度递进；概念先导可先用对应模块的 HTML 演示。
2. **VSCode 中运行**：每个 notebook 建议**从头到尾一次性运行**，避免中间跳过后导致变量未定义。
3. **遇错重启**：如果某个 cell 报错，建议 `Kernel → Restart & Run All` 从头运行。
4. **网络与数据**：6_cv、8_nlp 首次运行需要下载数据集/预训练模型；7_asr 需要麦克风；8_nlp 的 BERT 微调建议使用 GPU（Apple Silicon 会自动使用 MPS）。
5. **6_cv 拓展任务**：`6_cv/agent4video/` 记录了一次跨模型拓展实践——用同一份 prompt 让多个 AI 编程助手纯代码生成 60 秒三维短片《云图》，含成片与源码压缩包，详见 [6_cv/README.md](6_cv/README.md)。
6. **8_nlp 两个 notebook**：`8_teach_nlp.ipynb` 是完整版（BERT + GPT/LLM，79 cell）；`8_teach_nlp_markdown_teaching.ipynb` 是聚焦 BERT 情感分类的 39 cell 课堂版；配套 `app.py` 运行前需修改模型路径，见 [8_nlp/README.md](8_nlp/README.md)。

## 📂 目录结构

```
.
├── README.md                  ← 本文件
├── 1_kr/                      # 状态空间搜索
│   ├── 1_teach_kr.ipynb
│   ├── kr_animation.html      ← 5 案例交互演示
│   ├── parity/                ← 十五数码奇偶台（等轴测三维）
│   └── README.md
├── 2_search/                  # 8 数码搜索
│   ├── 2_teach_search.ipynb
│   ├── search_animation.html  ← 6 主题交互演示
│   ├── frontier-bench/        ← 边界台（等轴测三维，深/浅色）
│   ├── figure/ + frontier-bench*.html/preview-*.png  ← 早期兼容文件
│   └── README.md
├── 3_ci/                      # 遗传算法与粒子群优化
│   ├── 3_teach_ci.ipynb
│   ├── ci_animation.html      ← 5 主题交互演示
│   ├── ci_data.json           ← 内嵌 Iris/Wine 数据
│   ├── genetic-algorithm/     ← 育种机（等轴测三维）
│   ├── particle-swarm/        ← 搜索绘图台（等轴测三维）
│   ├── ga-bench/ + ga-bench.zip + 说明文档  ← 早期兼容版本
│   └── README.md
├── 4_ml/                      # 机器学习
│   ├── 4_teach_ml.ipynb
│   ├── ml_animation.html      ← 6 主题交互演示
│   ├── 动画演示说明.md
│   └── README.md
├── 5_nn/                      # 神经网络回归（红葡萄酒评分）
│   ├── 5_teach_nn.ipynb
│   ├── numpy_mlp.py           ← 手写 NumPy 实现
│   ├── data/                  ← 红酒与混凝土 CSV + README
│   ├── nn_regression_lab.html ← 9 页回归实验室
│   ├── html_data.json + build_html_data.py
│   ├── nn_animation.html      ← 概念动画（感知器 → Transformer）
│   ├── 回归实验室说明.md / 动画演示说明.md / Transformer教学讲义.md
│   └── README.md
├── 6_cv/                      # 计算机视觉
│   ├── 6_teach_cv.ipynb
│   ├── cv_animation.html      ← 8 章交互演示
│   ├── agent4video/           ← 拓展任务：纯代码 3D 短片《云图》
│   ├── saved_models_cifar/    ← Streamlit 应用 + 示例图
│   ├── saved_models_mnist/    ← Streamlit 应用 + 示例图
│   ├── data/ saved_models/ saved_models_house/  ← 占位目录
│   └── README.md
├── 7_asr/                     # 语音处理与识别
│   ├── 7_teach_asr.ipynb
│   └── README.md
└── 8_nlp/                     # 自然语言处理
    ├── 8_teach_nlp.ipynb                       ← 完整版（BERT + GPT/LLM）
    ├── 8_teach_nlp_markdown_teaching.ipynb     ← 课堂聚焦版（BERT）
    ├── app.py                                  ← Streamlit 应用
    ├── data/chnsenticorp/                      ← ChnSentiCorp 数据
    ├── models/                                 ← 模型配置与分词器
    ├── saved_models_bert/                      ← BERT 权重与 tokenizer（本地生成）
    └── README.md
```

## 👏 共创

欢迎各位老师同学贡献力量，期待与您的合作[📪](mailto:lzhzzzzgkbs@163.com).
