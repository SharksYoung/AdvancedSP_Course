# 水声信号处理项目 - Code Wiki

## 1. 项目概述

这是一个用于**水声信号处理**的MATLAB项目，包含信号检测、信道估计、信道优化和模式分类等多个模块。项目主要用于高级声学信号处理课程的教学和研究。

### 主要功能
- 信号检测算法（能量检测、Eckart滤波检测、归一化匹配滤波）
- 信道估计（最小二乘、MMSE、正交匹配追踪）
- 信道优化（模拟退火算法）
- 模式分类（EM算法）
- 信道建模（抽头延迟线模型）

---

## 2. 项目架构

### 2.1 目录结构
```
/workspace/
├── ClassificationCode/          # 分类相关代码
│   ├── CalcPyVec.m              # 计算后验概率
│   ├── ClassifyMeasurmentsEM3.m # EM算法分类
│   ├── ClusterDetect.mlx        # 聚类检测（实时脚本）
│   ├── EstParm.m                # 参数估计
│   ├── EvalStat.m               # 统计评估
│   └── GuessClassify.m          # 分类猜测
├── BandpassDetection.m          # 带通滤波检测
├── ChannelEstimateLS.m          # 最小二乘信道估计
├── ChannelEstimation.m          # 信道估计比较（LS vs MMSE）
├── ChannelEstimation2.m         # 信道估计2
├── ChannelOptimization.m        # 信道优化
├── DetectionComp.m              # 检测比较
├── Dockerfile                   # Docker容器配置
├── devcontainer.json            # 开发容器配置
├── EckartDetection.m            # Eckart滤波检测
├── EckartFilter.m               # Eckart滤波器
├── EnergyDetection.m            # 能量检测
├── NormalizedMF.m               # 归一化匹配滤波
├── OMP.m                        # 正交匹配追踪
├── SimulatedAnnealing.m         # 模拟退火算法
├── TapDelayLineModel.m          # 抽头延迟线信道模型
├── TwoTapChannel.m              # 两抽头信道
└── UnfilteredDetection.m        # 未滤波检测
```

### 2.2 模块依赖关系图
```
TapDelayLineModel.m
    ↓
ChannelEstimateLS.m  ──→  ChannelOptimization.m
    ↓                        ↓
ChannelEstimation.m    SimulatedAnnealing.m

EnergyDetection.m
    ├──→ BandpassDetection.m
    ├──→ EckartDetection.m
    └──→ UnfilteredDetection.m

NormalizedMF.m

ClassificationCode/
    ├── EvalStat.m
    ├── CalcPyVec.m
    └── ClassifyMeasurmentsEM3.m
```

---

## 3. 主要模块说明

### 3.1 信号检测模块

#### [EnergyDetection.m](file:///workspace/EnergyDetection.m)
**功能**：能量检测器，用于在噪声中检测信号
- **输入**：
  - `sig`：接收信号
  - `Pf`：虚警概率
- **输出**：
  - `FoundFlag`：检测标志（0=仅噪声，1=有信号）
  - `FoundLoc`：检测位置
- **关键算法**：使用滑动窗口计算能量，基于虚警概率计算检测阈值

#### [BandpassDetection.m](file:///workspace/BandpassDetection.m)
**功能**：带通滤波能量检测
- **输入**：带通滤波器参数、白噪声信号、非白噪声信号等
- **输出**：白噪声和非白噪声下的检测概率
- **依赖**：[EnergyDetection.m](file:///workspace/EnergyDetection.m)

#### [EckartDetection.m](file:///workspace/EckartDetection.m)
**功能**：Eckart滤波检测
- **输入**：信号、噪声参数
- **输出**：检测概率
- **依赖**：[EnergyDetection.m](file:///workspace/EnergyDetection.m)

#### [NormalizedMF.m](file:///workspace/NormalizedMF.m)
**功能**：归一化匹配滤波器
- **特点**：脚本文件，包含完整的信号生成、检测流程
- **参考文献**：R. Diamant, "Closed Form Analysis of the Normalized Matched Filter..."

### 3.2 信道建模模块

#### [TapDelayLineModel.m](file:///workspace/TapDelayLineModel.m)
**功能**：抽头延迟线信道模型
- **输入**：
  - `T_m`：最大时间
  - `R`：传播范围
  - `sigma2`：高斯脉冲分量标准差
- **输出**：
  - `h`：信道滤波器
- **功能**：生成水声信道的冲激响应，并可视化

### 3.3 信道估计模块

#### [ChannelEstimateLS.m](file:///workspace/ChannelEstimateLS.m)
**功能**：最小二乘（LS）信道估计
- **输入**：信道参数、信道模型函数
- **输出**：LS信道估计、导频信号、接收信号等
- **依赖**：[TapDelayLineModel.m](file:///workspace/TapDelayLineModel.m)

#### [ChannelEstimation.m](file:///workspace/ChannelEstimation.m)
**功能**：比较LS和MMSE信道估计性能
- **输出**：LS和MMSE估计的均方误差（MSE）

#### [OMP.m](file:///workspace/OMP.m)
**功能**：正交匹配追踪（OMP）算法
- **输入**：传输信号矩阵、接收信号
- **输出**：信道估计
- **用途**：稀疏信道估计

### 3.4 信道优化模块

#### [ChannelOptimization.m](file:///workspace/ChannelOptimization.m)
**功能**：使用模拟退火算法优化信道估计
- **输入**：信道参数、模拟退火参数
- **输出**：优化后的信道估计
- **依赖**：[ChannelEstimateLS.m](file:///workspace/ChannelEstimateLS.m), [SimulatedAnnealing.m](file:///workspace/SimulatedAnnealing.m)

#### [SimulatedAnnealing.m](file:///workspace/SimulatedAnnealing.m)
**功能**：模拟退火优化算法
- **输入**：初始解、温度参数、目标函数
- **输出**：优化后的解
- **特点**：用于l0范数稀疏重建

### 3.5 分类模块（ClassificationCode）

#### [EvalStat.m](file:///workspace/ClassificationCode/EvalStat.m)
**功能**：评估分布参数（均值、标准差、Beta因子）
- **输入**：测量数据、Beta估计标志
- **输出**：Mu、Sigma、Beta

#### [CalcPyVec.m](file:///workspace/ClassificationCode/CalcPyVec.m)
**功能**：计算后验概率
- **输入**：数据向量、类别、分布参数
- **输出**：后验概率

#### [ClassifyMeasurmentsEM3.m](file:///workspace/ClassificationCode/ClassifyMeasurmentsEM3.m)
**功能**：使用EM算法对测量进行聚类
- **输入**：测量数据、初始参数、迭代次数
- **输出**：估计的分布参数和后验概率
- **依赖**：[CalcPyVec.m](file:///workspace/ClassificationCode/CalcPyVec.m)

---

## 4. 关键函数说明

### 4.1 核心信号处理函数

| 函数名 | 文件路径 | 功能描述 |
|--------|---------|---------|
| `EnergyDetection` | [EnergyDetection.m](file:///workspace/EnergyDetection.m#L13) | 能量检测器 |
| `TapDelayLineModel` | [TapDelayLineModel.m](file:///workspace/TapDelayLineModel.m#L13) | 抽头延迟线信道模型 |
| `ChannelEstimateLS` | [ChannelEstimateLS.m](file:///workspace/ChannelEstimateLS.m#L16) | 最小二乘信道估计 |
| `OMP` | [OMP.m](file:///workspace/OMP.m#L12) | 正交匹配追踪 |
| `SimulatedAnnealing` | [SimulatedAnnealing.m](file:///workspace/SimulatedAnnealing.m#L19) | 模拟退火优化 |
| `ClassifyMeasurmentsEM3` | [ClassificationCode/ClassifyMeasurmentsEM3.m](file:///workspace/ClassificationCode/ClassifyMeasurmentsEM3.m#L1) | EM算法分类 |

### 4.2 关键参数说明

#### 信道模型参数
- `T_m`：最大时间（秒）
- `R`：传播范围
- `sigma2`：高斯脉冲分量标准差

#### 检测参数
- `Pf`：虚警概率（0 ≤ Pf ≤ 1）
- `Pfas`：虚警概率数组

#### 优化参数
- `T_Max`：初始温度
- `T_Min`：最终温度
- `L`：每个温度下的迭代次数
- `MaxStay`：冷却时间

---

## 5. 项目依赖与运行方式

### 5.1 环境要求
- **MATLAB**：需要支持信号处理工具箱
- **Docker**：可选，用于运行Stonefish模拟器

### 5.2 运行方式

#### MATLAB脚本运行
1. 打开MATLAB
2. 导航到项目目录 `/workspace`
3. 运行各个脚本文件：
   - 信号检测：运行 `NormalizedMF.m`
   - 信道估计：运行 `ChannelEstimateLS.m` 或 `ChannelEstimation.m`
   - 信道优化：运行 `ChannelOptimization.m`

#### Docker运行（Stonefish模拟器）
项目包含Docker配置，用于运行Stonefish水下模拟器：
```bash
# 构建Docker镜像
docker build -t stonefish-sim .

# 运行容器
docker run -it stonefish-sim
```

---

## 6. 参考文献

1. Yangyang Li, et al. "The Sparsity Adaptive Reconstruction Algorithm Based on Simulated Annealing for Compressed Sensing", 2019
2. R. Diamant, "Closed Form Analysis of the Normalized Matched Filter With a Test Case for Detection of Underwater Acoustic Signals", IEEE Access, 2016

---

## 7. 注意事项

1. 部分文件是教学演示代码，包含TODO注释
2. 需要MATLAB信号处理工具箱
3. Docker配置主要用于Stonefish模拟器，与MATLAB信号处理代码独立
