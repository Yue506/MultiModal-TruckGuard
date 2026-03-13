# MultiModal-TruckGuard (多模态重卡安全卫士)

\MultiModal-TruckGuard\ 是一个面向重型卡车与挂车的端到端多模态安全防护与盲区监测系统。本项目旨在解决大型车辆固有的多重盲区和复杂运动学（如内轮差）带来的安全隐患。系统整合了轻量化 BEVFusion 3D 感知、动态盲区规控预测、疲劳与分心监测（DMS）以及中央安全仲裁（包含 AEB 逻辑）等核心模块。同时，平台自带基于流媒体的 3D HMI 交互展示应用以及用于数据闭环的云端代理服务。作为一套软硬件协同的自动驾驶辅助系统（ADAS）解决方案，本项目适合在各类商用大车上部署，从而有效消除盲区事故风险，全方位提升行车安全。

## 目录结构

`	ext
MultiModal-TruckGuard/
├── assets/                  # 存放项目 Demo 视频、架构图、Logo 等
├── docs/                    # 设计文档、标定手册、毕设论文素材
│
├── src/                     # 核心代码
│   ├── perception/          # [mhy] 感知模块 (BEVFusion 轻量化版)
│   │   ├── models/          # 特征提取与融合网络 (Backbone, Head)
│   │   ├── iqa/             # IQA 图像质量评估算法
│   │   ├── config/          # 传感器内外参、模型超参数
│   │   └── inference.py     # 推理入口，输出 3D BBox + Occupancy
│   │
│   ├── planning/            # [wtf] 规控模块 (动态盲区引导)
│   │   ├── kinematics.py    # 大卡车/挂车运动学模型 (Ackermann)
│   │   ├── swept_path.py    # 动态多边形区域生成算法
│   │   └── prediction.py    # 时序位置预测 (Temporal Prediction)
│   │
│   ├── safety_dms/          # [whh] DMS 与 安全仲裁
│   │   ├── dms/             # 疲劳/分心检测逻辑
│   │   ├── arbitration.py   # 中央预警仲裁逻辑 (BSD+DMS 优先级)
│   │   └── aeb_logic.py     # AEB 触发与 TTC 计算
│   │
│   ├── hmi_app/             # [wcyk] App 展示与交互
│   │   ├── backend/         # FastAPI/Flask (接收车端数据流)
│   │   ├── frontend/        # Flutter/Unity (BEV 界面渲染)
│   │   └── api_spec.yaml    # 统一定义的数据交换接口
│   │
│   └── data_loop/           # 数据闭环模块 (共享)
│       ├── uploader.py      # 难样本筛选与加密上传
│       └── cloud_proxy.py   # 云端模拟接口
│
├── tools/                   # 辅助工具
│   ├── calibration/         # 摄像头与雷达联合标定工具
│   ├── data_converter/      # nuScenes 数据集转私有格式脚本
│   └── viz_bev.py           # 离线调试用的 BEV 可视化工具
│
├── tests/                   # 各模块单元测试
├── requirements.txt         # 环境依赖列表
├── docker-compose.yml       # 一键部署整个系统环境 (推荐)
└── README.md                # 项目主说明文档
`
