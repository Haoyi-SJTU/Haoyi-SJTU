

<img align="right" width="150" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/figure.jpg" alt="Haoyi Song" />

# Haoyi Song

<p align="left">
  <a href="./README.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-blue.svg" alt="Switch to Simplified Chinese" /></a>
</p>

I am a PhD student at the Institute of Robotics at Shanghai Jiao Tong University and an IEEE Student Member. I contributed to the textbook for the *Design and Manufacturing* course.

Email · [songhaoyi@sjtu.edu.cn](mailto:songhaoyi@sjtu.edu.cn) · Amateur radio callsign · [BH4HIE](https://www.qrz.com/db/BH4HIE)

<!-- <br clear="all" /> -->

<!-- [Education](#education) · [Research projects](#research-projects) · [Publications and patents](#publications-and-patents) · [GitHub](#github) -->

## Education

<img align="right" width="66" src="https://vi.sjtu.edu.cn/img/base/Logo.png" alt="Shanghai Jiao Tong University logo" />

- `PhD` Institute of Robotics, School of Mechanical Engineering, Shanghai Jiao Tong University

     📌 2020.09 – 2026.12  &emsp; 📍 Shanghai
  - Research focus — end-effector measurement and error compensation for cable-driven hyper-redundant robots

<img align="right" width="66" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/seu.png" alt="Southeast University logo" />

- `BA` School of Mechanical Engineering, Southeast University

     📌 2016.09 – 2020.06  &emsp; 📍 Nanjing


## Research projects

### 1. Synthesizing simulated error data for cable-driven robots with a neural network that embeds physical equations

To speed up the simulation of drive cable errors, this project uses a neural network with embedded physical equations, drawing on how world models incorporate physical knowledge. The network generates simulated error data in 62% less time than physics-based simulation. One first-author EI-indexed paper has been accepted.

<p align="center">
  <img width="25.36%" src="./figure/projects/simulation-network.png"
       alt="Neural network that embeds physical equations to synthesize residual error data" /><img width="24.49%" src="./figure/projects/simulation-cable-model.png"
       alt="Geometric model of the robot joints and drive cables" />
  <img width="33.05%" src="./figure/projects/simulation-testbench.png" alt="Test rig with joint encoders, force sensors, and drives" />
</p>

### 2. Combining physics-based priors and data-driven learning for error compensation in cable-driven robots

This method combines a kinematic prior with a multilayer perceptron (MLP) to compensate for motion errors in real time. The mean error was 0.18% of the arm length, a 49% reduction from the uncompensated baseline. The method runs online at 50 Hz. One first-author SCI-indexed paper is under review, and two applications for patents or software copyright registrations are pending.

<p align="center">
  <img width="35.76%" src="./figure/projects/compensation-method.png" alt="Cable-length error compensation using a kinematic prior and an MLP" />
  <img width="25.46%" src="./figure/projects/compensation-baselines.png" alt="Circular trajectory results for the proposed method, LSTM, and the baseline" />
  <img width="28.03%" src="./figure/projects/compensation-trajectories.png" alt="Tracking results and error curves for triangular, rectangular, and A-shaped trajectories" />
</p>

### 3. Visual–inertial fusion for robot end-effector pose estimation

This project estimates the end-effector pose of a robot arm using visual–inertial fusion with laser-assisted scale estimation. In confined-space tests, the method reduced mean error by 76% compared with DM-VIO. One first-author SCI-indexed paper has been published, and one patent has been granted.

<p align="left">
  <img width="34.11%" src="./figure/projects/pose-fusion-pipeline.png"
       alt="Six-degree-of-freedom end-effector pose estimation from camera, inertial, and laser data" />&nbsp;&nbsp;&nbsp;<img width="56.44%" src="./figure/projects/pose-laser-scale.png"
       alt="Visual–inertial odometry and laser-assisted scale constraints" />
</p>

### 4. Other research projects
- Dynamics-based evaluation of disturbance resistance and improvements to motion planning for cable-driven hyper-redundant robots
- Development of a vision-guided train uncoupling robot (contract research project involving 3D visual object recognition)
- Coordination methods for multiple mobile manipulators (multi-robot coordination framework and sensor fusion)

  <p>
    <img width="18.3%" src="./figure/projects/1.png" alt="Mobile manipulator coordination project image 1" />
    <img width="26.6%" src="./figure/projects/2.png" alt="Mobile manipulator coordination project image 2" />
    <img width="24%" src="./figure/projects/3.png" alt="Mobile manipulator coordination project image 3" />
    <img width="25.1%" src="./figure/projects/4.png" alt="Mobile manipulator coordination project image 4" />
  </p>

## Publications and patents

### Papers

1. [Visual–Inertial Fusion With Depth Measuring for Hyper-Redundant Robot’s End Under Constrained Environment](https://ieeexplore.ieee.org/document/10619992). *IEEE Transactions on Instrumentation and Measurement* (TIM) · IEEE I2MTC 2025. **(First author, SCI-indexed, published)**
2. [Disturbance Hyper-ellipsoid: A Metric for Evaluating Disturbance Resistance of Hyper-redundant Robots](https://doi.org/10.1007/s12555-026-00144-0). *International Journal of Control, Automation, and Systems*. **(First author, SCI-indexed, published)**
3. A Physics-Informed World Model for Cable-Length Residual Prediction in Cable-Driven Robots. *2026 IEEE International Conference on Robotics and Biomimetics* (ROBIO). **(First author, EI-indexed, accepted)**
4. **H. Song**, Z. Chai, X. Sheng, Z. Xiong, X. Zhu. [Cylinder Fitting of Coupler Using an Improved Genetic Algorithm](https://ieeexplore.ieee.org/document/9665109). *IEEE International Conference on Mechatronics and Machine Vision in Practice* (M2VIP 2021). **(First author, EI-indexed, published)**
5. [A Novel Semi-Coupled Hierarchical Motion Planning Framework for Cooperative Transportation of Multiple Mobile Manipulators](https://www.cambridge.org/core/journals/robotica/article/abs/novel-semicoupled-hierarchical-motion-planning-framework-for-cooperative-transportation-of-multiple-mobile-manipulators/25FA5B8B64030267388C0161E9E9CD03). *Robotica*. **(Second author, SCI-indexed, published)**
6. **H. Song**, J. Shi, C. Liu, W. Guo, X. Sheng. Physics-Informed Learning for Cable Residual Compensation in Cable-Driven Robots. *IEEE Robotics and Automation Letters*. **(First author, SCI-indexed, under review)**

### Patents

1. [Steering adjustment mechanism for a carbon-free vehicle](https://patents.google.com/patent/CN110102068B/en) · `ZL201910398073.3` **(First-listed inventor, granted invention patent)**
2. [Ball screw with a self-locking mechanism](https://patents.google.com/patent/CN110388430B/en) · `ZL201910699568.X` **(First-listed inventor, granted invention patent)**
3. [Quick-mount sensor mechanism for a hyper-redundant snake-like manipulator](https://patents.google.com/patent/CN116277154B/en) · `ZL202310301008.0` **(Second-listed inventor, granted invention patent)**
4. [Industrial camera gimbal with protection against dust and machining chips](https://patents.google.com/patent/CN114995027B/en) · `ZL202210752423.3` **(Granted invention patent)**

## GitHub

<p align="center">
  <img width="300" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/about.png" alt="Illustration from Haoyi Song’s GitHub profile" />
</p>

<p align="center">
  <a href="https://github.com/Haoyi-SJTU?tab=repositories">All repositories</a> ·
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=c%2B%2B">C++</a> ·
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=matlab">MATLAB</a> ·
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=python">Python</a>
</p>

---

<p align="center"><em>Crossing mountains, plains, and the surging waters of the Yellow and Yangtze rivers.</em></p>
