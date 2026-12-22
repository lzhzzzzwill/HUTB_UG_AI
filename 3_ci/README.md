# 3_ci — 遗传算法与粒子群算法 · 特征选择

## 教学内容

本实验介绍两种群体智能优化算法在特征选择问题中的应用：

- **遗传算法（Genetic Algorithm, GA）**：模拟生物进化过程（选择、交叉、变异），在鸢尾花（Iris）数据集上搜索最优特征子集。
- **粒子群优化算法（Particle Swarm Optimization, PSO）**：模拟鸟群觅食行为，在葡萄酒（Wine）数据集上搜索最优特征子集。

两种算法均从零实现，仅使用 `numpy`、`random`、`sklearn`，不依赖任何进化算法框架。

主 notebook 共 54 个 cell，按「遗传算法 · Iris」与「粒子群算法 · Wine」两段组织，末尾附 PCA 可视化与参考资料。

## 目录内容

| 文件 / 目录 | 说明 |
| --- | --- |
| `3_teach_ci.ipynb` | 主 notebook（54 个 cell）：GA · Iris 与 PSO · Wine 特征选择 |
| [`ci_animation.html`](ci_animation.html) | 面板式交互演示（5 个主题） |
| [`ci_data.json`](ci_data.json) | 内嵌 Iris / Wine 数据 |
| [`genetic-algorithm/`](genetic-algorithm/) | 育种机（等轴测三维实验台，深色 / 浅色 + [设计说明](genetic-algorithm/README.md)） |
| [`particle-swarm/`](particle-swarm/) | 搜索绘图台（等轴测三维实验台，深色 / 浅色 + [设计说明](particle-swarm/README.md)） |
| `ga-bench/`、`ga-bench.zip` | 早期 GA 育种台版本与压缩包（兼容保留） |
| [`GA育种台说明.md`](GA育种台说明.md)、[`动画演示说明.md`](动画演示说明.md) | 早期演示与面板动画的配套说明 |
| `README.md` | 本文件 |

### 核心概念

#### 遗传算法

| 生物学概念 | 遗传算法中的对应 | 作用 |
|-----------|-----------------|------|
| 种群 (Population) | 候选解集合 | 搜索的"人群" |
| 染色体 (Chromosome) | 一个候选解（0/1 串） | 表示特征选择方案 |
| 基因 (Gene) | 染色体上的一个位点 | 表示一个特征是否选中 |
| 适应度 (Fitness) | 交叉验证准确率 | 衡量解的好坏 |
| 选择 (Selection) | 轮盘赌选择 | 优胜劣汰 |
| 交叉 (Crossover) | 基因片段交换 | 产生新解 |
| 变异 (Mutation) | 基因位翻转 | 维持多样性 |

- **染色体编码**：二进制向量（1 = 选择该特征，0 = 不选）
- **适应度函数**：使用 KNeighborsClassifier（KNN, k=3）进行 5 折交叉验证，以平均准确率作为适应度值（纯准确率，无特征数惩罚项）
- **选择操作**：轮盘赌选择（Roulette Wheel Selection）；教学中提及锦标赛选择作为概念对比，未实现
- **交叉操作**：单点交叉（Single-Point Crossover）
- **变异操作**：按位翻转（0 变 1，1 变 0）

#### 粒子群算法

| 概念 | 说明 |
|------|------|
| 粒子 (Particle) | 一个候选解（连续位置向量） |
| 速度 (Velocity) | 决定粒子下一次移动的方向和距离 |
| 个体最优 (pBest) | 粒子自身历史最佳位置 |
| 全局最优 (gBest) | 整个种群的历史最佳位置 |

**速度更新公式**：

```
v[i] = w * v[i] + c1 * r1 * (pBest[i] - x[i]) + c2 * r2 * (gBest - x[i])
```

| 项 | 名称 | 含义 |
|----|------|------|
| w * v[i] | 惯性项 | 保持当前飞行方向 |
| c1 * r1 * (pBest - x) | 个体认知项 | 向自身历史最佳移动 |
| c2 * r2 * (gBest - x) | 社会项 | 向全局最佳移动 |

- **连续到离散转换**：位置值 > 0.5 视为选中该特征
- **适应度函数**：与 GA 相同，使用 KNN + 5 折交叉验证准确率

### GA 与 PSO 对比

| 比较维度 | 遗传算法 (GA) | 粒子群算法 (PSO) |
|---------|-------------|-----------------|
| 模拟对象 | 生物进化（自然选择） | 鸟群觅食（群体智能） |
| 核心操作 | 选择、交叉、变异 | 速度更新、位置更新 |
| 信息共享 | 间接（通过种群基因池） | 直接（pBest + gBest 指导） |
| 收敛速度 | 较慢 | 较快 |
| 局部最优 | 较不容易陷入 | 较容易早熟收敛 |
| 参数数量 | 较多（种群大小/交叉率/变异率） | 较少（w/c1/c2） |

## 环境要求

```bash
conda create -n teach python=3.10
conda activate teach
pip install numpy pandas matplotlib scikit-learn
```

| 库 | 用途 |
|----|------|
| `numpy` | 数据处理与矩阵运算 |
| `pandas` | 数据表格展示 |
| `matplotlib` | 种群热力图、适应度曲线、数据可视化 |
| `scikit-learn` | 数据集加载、KNN 分类器、交叉验证、PCA 降维 |

## 实验数据集

| 数据集 | 样本数 | 类别数 | 特征数 | 用途 |
|--------|--------|--------|--------|------|
| Iris（鸢尾花） | 150 | 3 | 4 | GA 特征选择 |
| Wine（葡萄酒） | 178 | 3 | 13 | PSO 特征选择 |

### Iris 特征
花萼长度、花萼宽度、花瓣长度、花瓣宽度

### Wine 特征（13 个化学特征）
Alcohol, Malic acid, Ash, Alcalinity of ash, Magnesium, Total phenols, Flavanoids, Nonflavanoid phenols, Proanthocyanins, Color intensity, Hue, OD280/OD315 of diluted wines, Proline

## 算法参数

### 遗传算法参数

| 参数 | 值 | 说明 |
|------|-----|------|
| POP_SIZE | 8 | 种群大小 |
| CHROM_LENGTH | 4 | 染色体长度（= Iris 特征数） |
| MAX_GEN | 6 | 最大代数 |
| CROSS_RATE | 0.8 | 交叉概率 |
| MUTATION_RATE | 0.15 | 变异概率 |
| RANDOM_SEED | 42 | 随机种子 |

### 粒子群算法参数

| 参数 | 值 | 说明 |
|------|-----|------|
| N | 10 | 粒子数 |
| DIM | 13 | 维度（= Wine 特征数） |
| MAX_ITER | 12 | 最大迭代次数 |
| w | 0.729 | 惯性权重 |
| c1 | 1.42 | 个体学习因子 |
| c2 | 1.42 | 群体学习因子 |
| THRESHOLD | 0.5 | 位置到二值化的阈值 |

## 实验流程

### GA 完整流程

```
初始化种群 → 评价适应度 → 选择（轮盘赌） → 交叉（单点） → 变异 → 评价 → 更新最优 → 循环
```

1. **初始化种群**：随机生成 8 个长度为 4 的二进制染色体，确保每个至少有一个 1
2. **评价**：每个个体用 KNN（k=3）+ 5 折交叉验证计算适应度
3. **选择**：轮盘赌选择，适应度高的个体有更高概率被选中
4. **交叉**：两两配对，以 0.8 概率在随机位置进行单点交叉
5. **变异**：每个基因位以 0.15 概率翻转
6. **精英保留**：若新一代最优优于历史最优，则更新
7. **可视化**：每代输出种群热力图和适应度柱状图，最终绘制适应度进化曲线（全局最优 + 平均适应度）

### PSO 完整流程

```
初始化位置和速度 → 评估 → 设置 pBest 和 gBest → 更新速度和位置 → 评估 → 更新 pBest 和 gBest → 循环
```

1. **初始化**：10 个粒子，位置在 [0, 1] 随机，速度在 [-0.2, 0.2] 随机
2. **评估**：每个粒子位置通过阈值 0.5 转为二值化选择，用 KNN（k=3）+ 5 折交叉验证计算适应度
3. **初始化 pBest/gBest**：初始位置设为 pBest，最优 pBest 设为 gBest
4. **迭代更新**：按速度更新公式更新每个粒子的速度和位置，裁切位置到 [0, 1]
5. **更新最优**：若当前适应度优于 pBest 则更新 pBest，若 pBest 优于 gBest 则更新 gBest
6. **可视化**：每次迭代输出 gBest 适应度和选中特征，绘制收敛曲线和特征数量变化曲线

## 结果分析

### GA 输出

- 每代种群热力图（观察染色体模式演化）
- 每代适应度柱状图（观察个体适应度分布）
- 适应度进化曲线：全局最优适应度与平均适应度随代数的变化
- 最终历史最优解：最优染色体及其对应的特征组合

### PSO 输出

- 每次迭代的 gBest 适应度、二值化表示、选中特征数及特征名称
- 收敛曲线：gBest 适应度随迭代次数的变化
- 特征数量变化曲线：gBest 选中特征数随迭代次数的变化

### 对比实验（仅 PSO, Wine 数据集）

使用全部 13 个特征与 PSO 选中的特征子集，分别用 KNN（k=3）+ 5 折交叉验证对比分类准确率：

- 全部 13 个特征的准确率
- PSO 选中特征的准确率
- PSO 减少的特征数

另提供 PCA 降维可视化，用于观察 PSO 选中特征后不同类别在二维空间中的分布。

## 注意事项

- **从零实现**：GA 和 PSO 均使用 `numpy`、`random`、`sklearn` 从零编写，未使用 `deap` 等进化算法框架。
- **随机性**：遗传算法和粒子群算法均为随机优化算法，每次运行结果可能不同。实验中使用 `RANDOM_SEED=42` 固定随机种子以保证可复现。
- **分类器**：适应度计算仅使用 KNeighborsClassifier（KNN），未使用决策树等其他分类器。
- **适应度函数**：适应度为纯交叉验证准确率，无特征数惩罚项。
- **交叉方式**：仅实现单点交叉（Single-Point Crossover）。
- **选择方式**：实现轮盘赌选择；教学中提及锦标赛选择作为概念对比，未在代码中实现。

## 参考资料

- 遗传算法可视化：https://rednuht.org/genetic_walkers/
- 粒子群可视化：https://thiagodnf.github.io/pso-simulator/
- 粒子群可视化：https://yashsax.github.io/Particle-Swarm-Visualizer/

---

## 🔧 交互式 HTML 教学演示

本模块配了 **一个面板式动画 + 两台等轴测三维实验台**，全部单文件、离线、零依赖。

### ci_animation.html — 面板式动画

**打开方式**：双击文件，或用浏览器打开，无需 Python 环境，无需联网。

**5 个演示主题**：

| 主题 | 对应 notebook 内容 | 动画里能看到什么 |
|------|-------------------|----------------|
| **GA · Iris 特征选择** | GA 流程 | 8 个个体 × 4 位染色体逐代演化；柱状图显示每个个体的五折准确率；条形图实时画出历史最优曲线 |
| **PSO · Wine 特征选择** | PSO 流程 | 10 个粒子 × 13 维位置逐维更新；彩色方块深浅表示位置值，标注选中标记；右下角实时显示 gBest 准确率和选中的 Wine 特征名 |
| **三维 PSO 实验室** | 拓展 | 24 个粒子在二维函数曲面上飞（Sphere 单峰 / Rastrigin 多峰），橙色点是历史最优，拖动可旋转视角 |
| **数据分布与特征** | 拓展 | Iris / Wine 散点图；可切换 PCA 投影（原始特征 PCA / PSO 选中特征 PCA） |
| **资料与课堂讲解** | 参考资料 | 三条外部链接 + 中文概念说明 + 建议课堂演示顺序 |

**可调节参数**：种群大小、变异率、交叉率、惯性 w、学习因子 c1/c2、随机种子——改完自动重算。

---

### genetic-algorithm/ — 育种机（台式 GA 仪器）

**打开方式**：
- `genetic-algorithm/index.html` — **深色版**（默认）
- `genetic-algorithm/index-light.html` — **浅色版**（投影仪更亮）

**为什么做了一台育种机？** `ci_animation.html` 是数据面板层面的演示；育种机把 GA 的每一步做成一台**真实可造的台式仪器**——机构本身把算法的道理讲出来。

| 算法概念 | 机器上的东西 | 动画里看到什么 |
|---------|------------|--------------|
| 种群（8 个体） | 条架上的 **8 根基因条** | 每根条上 8 个销钉：抬起 = 1，凹下 = 0 |
| 适应度评估 | **测量头** + 弹簧触针 + 棘轮 + 表盘 | 触针逐个扫过销钉，每顶起一个棘轮"咔"一下，指针跳一格；8 个走完，指针读数 = 分数 |
| 选择（保留最优） | 分数最高的两根条**留在槽里**不动 | 分数最低的两根被夹爪提起当副本 |
| 单点交叉 | **模座** + 刀片 + **传送梭** | 模座滑到切点，一刀把两份副本同时切断；两台传送梭错开高度把尾段交叉换位 |
| 变异 | **冲头** | 滑到被抽中的那一位，同时打掉两份副本的这一位 |
| 收敛曲线 | **记录仪纸带** + 计数器窗口 | 每代走纸一格，笔沿横向画"本代最好分数"；最近 9 代可见，旧的向左滑出 |
| 数字一致性 | `live.mjs` | 图上每个数（分数、切点、变异位、代数）都是页面里跑的真算法，不是摆好的 |

**一轮完整动作（约 11 秒）**：逐条测量 → 取出最差两条 → 复制父代 → 切断 → 交换尾段 → 压接 → 变异 → 回位 → 换行。

**操作**：
- **空格**：开始 / 暂停自动运行（打开后约 1 秒自动开始）
- **← → Home End**：在 8 根条之间逐条移动 / 跳到两端
- **悬停基因条**：机头自动走到那一条，触针当场扫一遍，表盘同步读数
- **prefers-reduced-motion**：停在一帧诚实读数上，不自动运行

**重新生成**：

```bash
cd 3_ci/genetic-algorithm
node build.mjs           # index.html（深色）
node build.mjs --light   # index-light.html（浅色）
```

详细设计说明见 [genetic-algorithm/README.md](./genetic-algorithm/README.md)。

---

### particle-swarm/ — 搜索绘图台（台式 PSO 机床）

**打开方式**：
- `particle-swarm/particle-swarm.html` — **深色版**
- `particle-swarm/particle-swarm-light.html` — **浅色版**

**为什么做了一台绘图台？** PSO 的核心是"一群粒子在适应度地形上飞"——绘图台把这个场景做成一台机床：**等高线台阶 = 适应度地形，六枚磁力滑块 = 粒子，细杆小旗 = pBest，灯塔 = gBest，记录纸 = 收敛曲线**。

| 算法概念 | 机器上的东西 | 动画里看到什么 |
|---------|------------|--------------|
| 适应度地形 | **等高线台阶**（9 层） | marching squares 生成等高线，RDP 简化；主峰在左、次峰在右前、小丘在后方 |
| 粒子（6 枚） | 磁力滑块 | 标准全局最优 PSO：`v ← ωv + c₁r₁(p−x) + c₂r₂(g−x)`，`x ← x + v` |
| 个体最优 pBest | 每枚滑块上的**细杆小旗** | 指向该粒子历史最佳位置 |
| 全局最优 gBest | 场地中央的**灯塔** | 立在全群当前最优位置 |
| 惯性权重 ω | **台面横向拖动** | 0.30 – 0.95 可调，旋钮随动 |
| 收敛 | 灯塔连续 9 代不再移动 | 记录纸 gbest 走平 → 自动换种子重来 |
| 读数一致性 | `model.mjs` 唯一模型 | 构建脚本和网页跑同一份代码；滑块台阶级数 = 它所在位置的适应度层 |

**操作**：
- **横向拖动**：设定惯性权重 ω
- **点击台面 / 空格 / Enter**：重新撒点（下一组种子）
- **← → ↑ ↓ Home End**：ω 微调 / 到两端
- **无操作约 N 秒**：自动一轮轮跑（撒点 → 迭代 → 收敛 → 换种子）
- **prefers-reduced-motion**：不做缓动、不自动跑，按键/点击后跳一步

**重新生成**：

```bash
cd 3_ci/particle-swarm
node build.mjs           # particle-swarm.html（深色）
node build.mjs --light   # particle-swarm-light.html（浅色）
```

详细设计说明见 [particle-swarm/README.md](./particle-swarm/README.md)。

---

### ci_data.json — 内嵌数据集

Iris（150×4+类别）和 Wine（178×13+类别）两份完整数据，被 `ci_animation.html` 直接加载。这样面板式演示不需要联网下载 `scikit-learn` 数据集，也不需要 Python。

---

### 历史兼容版本

`ga-bench/`（`ga-bench.html` 浅色、`ga-bench-dark.html` 深色）是早期版本的 GA 育种台，`ga-bench.zip` 为其打包文件，`GA育种台说明.md` 与 `动画演示说明.md` 为对应说明。当前推荐使用 `genetic-algorithm/`（新版育种机）与 `particle-swarm/`（PSO 搜索绘图台）；早期文件保留用于兼容旧链接与课堂对比。

---

## 目录结构

```
3_ci/
├── 3_teach_ci.ipynb        ← 主 notebook（54 cell，GA + PSO）
├── README.md                ← 本文件
├── ci_data.json             ← 内嵌 Iris/Wine 数据
├── ci_animation.html        ← 交互式教学演示（面板式，5 主题）
├── 动画演示说明.md           ← ci_animation.html 的配套说明
├── genetic-algorithm/       ← 🎨 育种机 · GA 等轴测三维实验台（当前版本）
│   ├── index.html               （深色版，双击打开）
│   ├── index-light.html         （浅色版）
│   ├── build.mjs                构建脚本
│   ├── live.mjs                 页面活体行为（真 GA 算法）
│   ├── see.mjs                  调试：SVG → ASCII 线稿核对
│   ├── kit/                     anatomy 等轴测工具链
│   ├── scripts/inline-kit.mjs   工具包内联
│   ├── shots/                   验证截图
│   └── README.md                育种机详细设计（含 7 章）
├── particle-swarm/          ← 🎨 搜索绘图台 · PSO 等轴测三维机床
│   ├── particle-swarm.html      （深色版）
│   ├── particle-swarm-light.html（浅色版）
│   ├── model.mjs                适应度场 + PSO（构建与网页共用）
│   ├── contour.mjs              marching squares 等高线生成
│   ├── build.mjs                构建脚本
│   ├── kit/                     anatomy 等轴测工具链
│   ├── shots/                   验证截图（desk / light / phone / ...）
│   └── README.md                绘图台详细设计
├── ga-bench/                ← 早期 GA 育种台（浅色 / 深色 + 源码 + shots）
├── ga-bench.zip             ← 早期 GA 育种台压缩包
└── GA育种台说明.md           ← 早期 GA 育种台的配套说明
```

更多设计说明见仓库根目录 [飞书使用指南](https://zcny2hyusvg5.feishu.cn/wiki/IbrqwAI3QieTZykBvOWcIjN6nRf)。
