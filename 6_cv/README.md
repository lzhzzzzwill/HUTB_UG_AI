# 6_cv -- 计算机视觉实验

## 教学内容

本 Jupyter Notebook（`6_teach_cv.ipynb`，共 166 个 cell）覆盖四个实验，贯穿图像分类与回归任务，核心教学思路是对比**传统机器学习方法（像素展平）**与**卷积神经网络（CNN）**在图像任务上的性能差异。

另配一个单文件、离线可用的交互式教学演示 [`cv_animation.html`](cv_animation.html)，把图像张量、卷积、池化、网络张量流、平移对比、旋转回归、多模态房价和混淆矩阵做成可操作页面。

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

## 🔧 交互式 HTML 教学演示

本模块配了一个单文件、离线可用的交互式教学演示：**cv_animation.html**。

**打开方式**：双击文件，或用浏览器打开；不需要 Python，也不需要联网。

**8 个演示主题**：

| 章节 | 对应 notebook | 页面里能看到什么 |
| --- | --- | --- |
| **00 图像张量** | 实验 1/2 的数据读取 | 真实 MNIST 数字的 1×28×28 灰度网格、CIFAR-10 的 3×32×32 RGB 与三通道拆图；悬停查看像素坐标、展平下标与标准化值；「打乱像素」演示空间结构被破坏 |
| **01 卷积** | SimpleCNN / SimpleMNISTCNN 的 Conv2d | 真实手写数字上，3×3 卷积核逐格滑动得到输出特征图；5 种核（垂直/水平边缘、均值模糊、锐化、浮雕）与 ReLU 开关、步长 1/2、填充 0/1；悬停任意输出格看 3×3 输入窗口、乘积表与乘加和；可自动扫描 |
| **02 池化·感受野** | MaxPool2d(2,2) 与特征图形状 | Conv+ReLU 28×28 → 池化 14×14；点池化格，高亮 2×2 卷积窗口与 4×4 输入感受野；最大/平均池化切换；SimpleMNISTCNN 的形状与参数量表 |
| **03 CNN 张量流** | 各实验的 DebugCNN 打印 | CIFAR-10 SimpleCNN、SimpleMNISTCNN、RotationCNN、HousePriceCNN、MultiModalHouseCNN 五个模型；点击任意层看输出形状、参数量与计算公式；「逐层前向」自动高亮；参数量对数条形图 |
| **04 为什么卷积** | 展平 vs CNN | 手写数字 1 左右平移 −4～4 像素：展平模板余弦相似度随平移下降，卷积核最大响应保持不变；权重共享与参数量对比（784→128 全连接 100,480 vs 3×3×16 卷积 160） |
| **05 旋转回归** | 实验 3 Fashion-MNIST | 旋转真实 Fashion-MNIST 服饰 −45°～45°；内嵌 Ridge 权重实时预测角度，显示绝对误差与测试 MAE/RMSE/R²；当前服饰预测曲线与测试集散点；对照分类→回归只需改最后一层 |
| **06 多模态房价** | 实验 4 House Prices | 合成房价数据上比较「只用图像分支 / 只用表格特征 / 图像 + 表格」的测试 R²；拖动 bed、bath、sqft、n_citi 与图像外观分实时看三种预测与真实期望价；MultiModalHouseCNN 的分支结构 |
| **07 混淆矩阵·自测** | 实验 2 的混淆矩阵与错误样本 | 真实 MNIST 上「像素展平 + 逻辑回归」的 10×10 混淆矩阵（样本数/行内比例切换）；点格子看数量、占比、召回率、精确率；最常混淆数字对；9 张错题的概率读数；6 道自测题 |

**操作**：

- 顶部标签或键盘 `1`–`8` 切换章节；地址栏 `#4` 可直接停在某一页
- 01 卷积页：悬停输出特征图选格子，`扫描` 自动逐个滑过窗口
- 02 池化页：悬停/点击 14×14 池化格，联动高亮输入感受野
- 03 张量流页：点层查看公式，`逐层前向` 自动高亮
- 05 旋转页：拖动角度滑杆或点 `自动旋转`；06 房价页：拖动 5 个滑杆

**数字口径**：

- 00/01/02/04 的 MNIST 图像是 MNIST 测试集真实样本；卷积、池化、平移对比都在浏览器里实时计算（卷积核为教学用固定核）。
- 03 的形状与参数量按 notebook 中的模型定义计算：SimpleCNN 268,650、SimpleMNISTCNN 206,922、RotationCNN 205,761、HousePriceCNN 2,120,993、MultiModalHouseCNN 2,121,393。
- 05 的 Ridge 权重由本页用 Fashion-MNIST 旋转子集复算（3,000 训练 / 800 测试，α = 1，角度 −45°～45°；MAE ≈ 11.2°、RMSE ≈ 14.9°、R² ≈ 0.662）；不是 notebook 的 RotationCNN 结果。
- 07 的混淆矩阵与错题来自本页复算的「像素展平 + 逻辑回归」（MNIST 训练 5,000 / 测试 1,000；准确率 88.9%）；notebook 的 CNN 训练结果未在本页运行。
- 06 是合成教学数据（150 训练 / 50 测试，外观分 + 4 个表格特征 → log 房价），用来演示多模态融合的直觉，不是 SoCal 房价实测。

---

## 环境要求

```bash
conda activate teach
pip install torch torchvision numpy pandas matplotlib scikit-learn tqdm pillow kagglehub
```

| 库 | 用途 |
|----|------|
| `torch` / `torchvision` | CNN 构建、CIFAR-10 / MNIST / Fashion-MNIST 数据集加载 |
| `kagglehub` | 下载 House Prices and Images - SoCal 房价数据集 |
| `sklearn` | 传统方法（Logistic Regression、Ridge 回归）、评估指标 |
| `PIL` | 图像读取与预处理 |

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
- **训练时间**：CIFAR-10 CNN 训练默认 5 个 epoch，适合 90 分钟课堂演示；电脑较慢可减至 3 个 epoch，想获得更好结果可增至 10--20 个 epoch。
- **Early Stopping**：所有 CNN 训练均配置了早停机制（验证集连续 5 个 epoch 不提升则停止），训练完成后自动恢复最佳模型参数。
- **过拟合观察**：对比训练集和测试集的准确率曲线 -- 如果训练准确率远高于测试准确率，可能出现过拟合，这是课堂讲解的重要案例。
- **模型保存**：CIFAR-10 和 MNIST 的 CNN 模型分别保存到 `saved_models_cifar/` 和 `saved_models_mnist/` 目录。
- **模型应用**：可通过 `streamlit` 构建本地ui，使用外部数据集进行测试演示。
```python
streamlit run app.py
```
