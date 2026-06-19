# 中奖概率倍儿高

本程序现在采用本地 Web 单页界面。启动后会在本机开启 `127.0.0.1:8765` 服务并自动打开浏览器；Python 只负责本地 API、网络采集、数据持久化和调用 C DLL，界面动画与展示由网页完成。

## 启动

```powershell
powershell -ExecutionPolicy Bypass -File .\run_app.ps1
```

编译 C17 核心：

```powershell
powershell -ExecutionPolicy Bypass -File .\build_core.ps1
```

`cpp_core` 目录包含 `CMakeLists.txt`，可直接用 JetBrains CLion 打开。打包脚本会优先用本机可用的 C 编译器生成 64 位 `lottery_core.dll`。

## 数据与音频

- 开奖数据：`data/draws.json`
- 预测批次：`data/predictions.json`
- 模型状态：`data/model_state.json`
- 加载音效：`assets/audio/start_lucky.mp3`
- 结束音效：`assets/audio/finish.mp3`

## 当前功能

- 本地 Web 单页操作台，固定网格布局和 CSS 运行动画，避免桌面控件重排不稳定。
- 红球与蓝球分成两套测算系统，UI 分别展示每个模型的红球 Top 组合、蓝球 Top 号码和置信度。
- 测算设置支持手动设置每模型测算次数、自适应次数、展示前 N 组、投入金额。
- 官网采集会同步保存当期奖池 `poolmoney`、销量、各奖级实际奖金和福运奖字段。
- 福运奖不再手动设置，按当期开奖奖池是否达到 15 亿元自动判断并展示。
- 验证收益优先按当期官方奖级奖金计算；旧数据没有奖金明细时使用固定奖级默认值。
- C17 DLL 使用静态预分配内存、位运算、固定探测上限，支持大规模采样。
- C 头文件 `lottery_core_config.h` 固化早停、收敛阈值、最大迭代、过拟合判定阈值等参数。
- 五类算法包含早停/收敛/最大迭代限制：EWMA、GPD、频繁项集、混合马尔可夫、多尺度 GBDT。
- C 核回归验证包含前向滚动、时序 K 折、随机基准 t 值、消融实验、稳健扰动。

## 打包

```powershell
powershell -ExecutionPolicy Bypass -File .\package_app.ps1
```

输出：

- `dist\中奖概率倍儿高.exe`
- `中奖概率倍儿高_可运行版.zip`

## 重要说明

彩票开奖结果是随机事件。界面中的预估概率和预期收益是模型归一化置信度与奖级规则推算结果，只用于排序和复核，不构成真实中奖概率承诺。
