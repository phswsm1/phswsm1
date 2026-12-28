# Hi, I'm Gyeongmin Park (박경민) 👋

**Mechanical Engineering Undergraduate @ Pusan National University**  
Bridging **Mechanical Systems & Control** with **Physical AI, Computer Vision, and Edge Computing**.

---

### 🎯 Focus Areas
- **Physical AI & Smart Factory (PHM)**: Applying AI/ML to physical machinery, vibration diagnostics, and predictive maintenance
- **Control & Robotics**: Dynamic modeling (`Simscape Multibody`), PID control, IMU sensor fusion, and autonomous rover odometry
- **Edge AI & Computer Vision**: On-device TinyML (`ESP32S3`), `OpenCV`, `MediaPipe`, `YOLOv8`, and real-time vision pipelines

---

### 🛠 Tech Stack

| Category | Tools & Technologies |
| :--- | :--- |
| **Mechanical & Simulation** | `Creo` · `MATLAB` · `Simulink` · `Simscape Multibody` · `Ansys / SpaceClaim` · `CadQuery (OCP)` · `3D Printing` |
| **AI & Computer Vision** | `Python` · `Scikit-learn` · `Trimesh` · `OpenCV` · `MediaPipe` · `YOLOv8` · `DTW` · `Edge Impulse (TinyML)` |
| **Embedded & Control** | `Arduino (UNO / Mega 2560)` · `XIAO ESP32S3` · `Raspberry Pi` · `BNO055 IMU` · `PID` · `BLE` · `I2C / UART` |

---

### 🏆 Selected Projects & Achievements

- **[AI-Driven 3D CAD Assembly Disassembler & Auto-Annotation (`cad-ai-substructuring`)](https://github.com/phswsm1/cad-ai-substructuring)** *(v3 Live — SDL Research Extension)*
  - Disassembles single `.step` CAD assemblies into lossless individual `.step` parts via `CadQuery / OpenCASCADE` and clusters unlabeled/damaged parts by shape & size (`D2 PCA` + surface normals + principal-axis OBB, **96.0% Purity / 84.1% ARI** on complex CAD; **0.8588 Silhouette** on `.step` assembly) with an ANSYS SpaceClaim V23 bridge & local 3D HTML simulator.
- **Smart Baby Sleep Care System** *(2025 Wearable AI Edge Computing Project — **Grand Prize / 대상**)*
  - Built an on-device TinyML & BLE notification wearable on `XIAO ESP32S3` with PSRAM optimization and circular UI.
- **2-Axis Active Gimbal for Firefighting Bambi Bucket** *(16th KSME Student Design Competition, 2026)*
  - Modeled dynamics in `Simulink / Simscape Multibody` and implemented `Arduino Mega + BNO055` PID control, reducing translational RMS angle error by **66.0%** (`9.98° → 3.39°`).
- **Autonomous Tracked Pick-and-Place Rover** *(2026 PNU International PBL — **Best Team Member / 장려상**)*
  - Designed 3D-printed grippers and tuned tracked-robot odometry slip calibration (`1.55`) & heading PID with `Raspberry Pi + Arduino`.
- **AI·IoT Automated Cattle Feed Cutter** *(CS2025 Global Engineering Volunteering, Indonesia — **1st Place / 1등**)*
  - Led a 6-member Korea–Indonesia team to build and deploy a field-ready IoT hardware prototype in Pangalengan.
- **CertAR / Vision-Cert / CareView** *(2025 Hana Social Venture **Excellence Award / 우수상**, InterHack Thailand, Startup Projects)*
  - Designed real-time `OpenCV + MediaPipe + YOLOv8 + DTW` vision architectures for hands-free AR practice and elderly fall-detection care.

---

### 🗺 AI Engineering Portfolio Roadmap

1. ✅ **[`cad-ai-substructuring`](https://github.com/phswsm1/cad-ai-substructuring)** *(v3 Live)* — Single `.step` assembly disassembler, shape/size unsupervised clustering, auto-annotation folders & SpaceClaim bridge/simulator
2. 🔜 **`phm-vibration-ai`** *(Planned)* — Rotating machinery vibration analysis (`FFT / STFT`) & anomaly detection (`1D-CNN / LSTM Autoencoder`)
3. 🔜 **`pid-vs-rl-control`** *(Planned)* — Quantitative benchmark between Classical PID and Reinforcement Learning / PINN controllers
4. 🔜 **`active-gimbal-pid-control`** *(Archiving)* — Simscape model, Arduino PID firmware, and disturbance test visualizations

---

### 📫 Contact & Links
- **GitHub**: [@phswsm1](https://github.com/phswsm1)
- **Email**: [phswsm1@naver.com](mailto:phswsm1@naver.com)
- **Phone**: `+82 010-7536-3144`
- **Major**: School of Mechanical Engineering, Pusan National University (Class of 2022)
