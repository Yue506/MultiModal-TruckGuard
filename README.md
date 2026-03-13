# MultiModal-TruckGuard

\MultiModal-TruckGuard\ is an end-to-end multi-modal safety protection and blind-spot monitoring system designed for heavy trucks and trailers. This project aims to address the safety hazards caused by the inherent blind spots and complex kinematics (such as off-tracking and swept path) of large vehicles. The system integrates core modules including lightweight BEVFusion 3D perception, dynamic blind-zone planning and prediction, Driver Monitoring System (DMS), and a central safety arbitration module (including AEB logic). Additionally, the platform provides a streaming-based 3D HMI application and a data-loop cloud proxy service. As a hardware-software co-designed Advanced Driver Assistance System (ADAS) solution, it is well-suited for deployment on commercial large vehicles to effectively prevent blind-spot accidents and enhance overall driving safety.

## Directory Structure

`	ext
MultiModal-TruckGuard/
├── assets/                  # Project Demo videos, architecture diagrams, logos, etc.
├── docs/                    # Design docs, calibration manuals, thesis materials
│
├── src/                     # Core code
│   ├── perception/          # [mhy] Perception module (Lightweight BEVFusion)
│   │   ├── models/          # Feature extraction & fusion networks (Backbone, Head)
│   │   ├── iqa/             # IQA (Image Quality Assessment) algorithms
│   │   ├── config/          # Sensor intrinsics/extrinsics, model hyperparameters
│   │   └── inference.py     # Inference entry point, outputs 3D BBox + Occupancy
│   │
│   ├── planning/            # [wtf] Planning & Control (Dynamic blind zone guidance)
│   │   ├── kinematics.py    # Truck/Trailer kinematics model (Ackermann)
│   │   ├── swept_path.py    # Dynamic polygonal area generation algorithm
│   │   └── prediction.py    # Temporal position prediction
│   │
│   ├── safety_dms/          # [whh] DMS and Safety Arbitration
│   │   ├── dms/             # Fatigue/Distraction detection logic
│   │   ├── arbitration.py   # Central warning arbitration (BSD+DMS Priority)
│   │   └── aeb_logic.py     # AEB trigger and TTC calculation
│   │
│   ├── hmi_app/             # [wcyk] App display and interaction
│   │   ├── backend/         # FastAPI/Flask (receives vehicle data streams)
│   │   ├── frontend/        # Flutter/Unity (BEV interface rendering)
│   │   └── api_spec.yaml    # Unified data exchange interface specifications
│   │
│   └── data_loop/           # Data Loop module (Shared)
│       ├── uploader.py      # Hard sample filtering and encrypted upload
│       └── cloud_proxy.py   # Cloud simulation interface
│
├── tools/                   # Auxiliary tools
│   ├── calibration/         # Camera and Radar joint calibration tool
│   ├── data_converter/      # nuScenes dataset to private format script
│   └── viz_bev.py           # Offline BEV visualization tool for debugging
│
├── tests/                   # Unit tests for various modules
├── requirements.txt         # Environment dependencies
├── docker-compose.yml       # One-click system environment deployment
└── README.md                # Main project documentation
`
