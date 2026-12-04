
 switch to <a href="./README.en.md"><img src="https://img.shields.io/badge/Language-English-blue.svg" alt="Switch to English" /></a>
</p>


# 宋浩艺
<img align="right" width="158" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/figure.jpg" alt="宋浩艺" />
<p align="left">


上海交通大学机器人研究所博士研究生，IEEE 学生会员。参编《设计与制造》课程教材。

博士课题：绳驱动超冗余机器人末端位姿测量与误差补偿研究

电子邮箱 · [songhaoyi@sjtu.edu.cn](mailto:songhaoyi@sjtu.edu.cn)　·　业余无线电呼号 · [BH4HIE](https://www.qrz.com/db/BH4HIE)

## 教育经历

<img align="right" width="58" src="https://vi.sjtu.edu.cn/img/base/Logo.png" />

- `PhD` 上海交通大学机械与动力工程学院机器人研究所

     📌 2020.09 – 2026.12  &emsp; 📍 上海

<img align="right" width="58" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/seu.png" />

- `BA` 东南大学机械工程学院

     📌 2016.09 – 2020.06  &emsp; 📍 南京


## 研究项目

### 1. 嵌入公式先验的神经网络：绳驱动机器人误差仿真数据合成

围绕驱动绳误差的物理仿真慢的问题，参考世界模型对物理知识的嵌入，构造嵌入物理公式先验的神经网络生成仿真数据。相较物理仿真耗时降低62%。接收一作EI论文1篇。

<p align="center">
  <img width="25.36%" src="./figure/projects/simulation-network.png"
       alt="嵌入物理公式先验的残差数据合成网络" /><img width="24.49%" src="./figure/projects/simulation-cable-model.png"
       alt="机器人关节与驱动绳的几何模型" />
  <img width="33.05%" src="./figure/projects/simulation-testbench.png" alt="带关节编码器、力传感器和驱动器的实验平台" />
</p>

### 2. 物理先验+数据学习：绳驱动机器人误差补偿

围绕驱动绳误差补偿问题，构造运动学先验+MLP网络方法实时补偿运动误差。平均误差/臂长0.18%，较无补偿基线方法降低49%。在线运行频率50Hz。在审一作SCI论文1篇。在申专利/软著2项。

<p align="center">
  <img width="35.76%" src="./figure/projects/compensation-method.png" alt="融合运动学先验与 MLP 的绳长误差补偿方法" />
  <img width="25.46%" src="./figure/projects/compensation-baselines.png" alt="所提方法、LSTM 与基线方法的圆形轨迹实验对比" />
  <img width="28.03%" src="./figure/projects/compensation-trajectories.png" alt="三角形、矩形及字母 A 轨迹的跟踪与误差曲线" />
</p>

### 3. 视觉-惯性融合：机械臂末端位姿测量

围绕机器人在受限环境的末端位姿测量问题，提出激光辅助尺度估计的视觉-惯性融合方法。在受限环境测试中对比DM-VIO的平均误差降低76%。发表一作SCI论文1篇，专利授权1项。

<p align="left">
  <img width="34.11%" src="./figure/projects/pose-fusion-pipeline.png"
       alt="融合相机、惯性传感器和激光的末端六维位姿估计流程" />&nbsp;&nbsp;&nbsp;<img width="56.44%" src="./figure/projects/pose-laser-scale.png"
       alt="视觉惯性里程计与激光辅助尺度约束示意" />
</p>

### 4. 其他项目/课题
- 基于动力学建模的绳驱动超冗余机器人抗扰动能力评估与规划改进
- 视觉引导摘钩机器人研制（横向项目，开展3D视觉目标识别）
- 多移动机械臂协作方法研究（开展多机协同框架与感知融合）

  <p>
    <img width="18.3%" src="./figure/projects/1.png" alt="多移动机械臂协作研究配图 1" />
    <img width="26.6%" src="./figure/projects/2.png" alt="多移动机械臂协作研究配图 2" />
    <img width="24%" src="./figure/projects/3.png" alt="多移动机械臂协作研究配图 3" />
    <img width="25.1%" src="./figure/projects/4.png" alt="多移动机械臂协作研究配图 4" />
  </p>

## 论文与专利

### 学术论文

1. [Visual–Inertial Fusion With Depth Measuring for Hyper-Redundant Robot’s End Under Constrained Environment](https://ieeexplore.ieee.org/document/10619992). *IEEE Transactions on Instrumentation and Measurement* (TIM) · IEEE I2MTC 2025.**（SCI 一作，已发表）**
2. [Disturbance Hyper-ellipsoid: A Metric for Evaluating Disturbance Resistance of Hyper-redundant Robots](https://doi.org/10.1007/s12555-026-00144-0). *International Journal of Control, Automation, and Systems*. **（SCI 一作，已发表）**
3. A Physics-Informed World Model for Cable-Length Residual Prediction in Cable-Driven Robots. *2026 IEEE International Conference on Robotics and Biomimetics* (ROBIO). **（EI 一作，已接收）**
4. **H. Song**, Z. Chai, X. Sheng, Z. Xiong, X. Zhu. [Cylinder Fitting of Coupler Using an Improved Genetic Algorithm](https://ieeexplore.ieee.org/document/9665109). *IEEE International Conference on Mechatronics and Machine Vision in Practice* (M2VIP 2021).**（EI 一作，已发表）**
5. [A Novel Semi-Coupled Hierarchical Motion Planning Framework for Cooperative Transportation of Multiple Mobile Manipulators](https://www.cambridge.org/core/journals/robotica/article/abs/novel-semicoupled-hierarchical-motion-planning-framework-for-cooperative-transportation-of-multiple-mobile-manipulators/25FA5B8B64030267388C0161E9E9CD03). *Robotica*. **（SCI 二作，已发表）**
6. **H. Song**, J. Shi, C. Liu, W. Guo, X. Sheng. Physics-Informed Learning for Cable Residual Compensation in Cable-Driven Robots. *IEEE Robotics and Automation Letters* **（SCI一作，审稿中）**

### 专利

1. [一种无碳小车转向调节机构](https://patents.google.com/patent/CN110102068B/zh) · `ZL201910398073.3`  **（第一发明人，授权发明专利）**
2. [一种带有自锁结构的滚珠丝杠](https://patents.google.com/patent/CN110388430B/zh) · `ZL201910699568.X`  **（第一发明人，授权发明专利）**
3. [一种超冗余蛇形机械臂传感器快装机构](https://patents.google.com/patent/CN116277154B/zh) · `ZL202310301008.0`  **（第二发明人，授权发明专利）**
4. [一种防止灰尘和机加工切屑等污染物接触或进入的工业相机云台](https://patents.google.com/patent/CN114995027B/zh) · `ZL202210752423.3`  **（授权发明专利）**
5. 一种张力传感器安装机构 **（第二发明人，受理发明专利）**
6. 一种高精度微型关节编码器 **（第二发明人，受理发明专利）**

## GitHub

<p align="center">
  <img width="300" src="https://raw.githubusercontent.com/Haoyi-SJTU/Haoyi-SJTU/main/figure/about.png" alt="Haoyi-SJTU 的个人主页配图" />
  <div align="left"> <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Haoyi-SJTU&hide=TeX,html&hide_title=true&hide_border=true&layout=compact&langs_count=6&text_color=000&icon_color=fff&bg_color=ccebc5,a8ddb5,7bccc4,4eb3d3&theme=graywhite" /> 
</p>


<p align="center">
  <a href="https://github.com/Haoyi-SJTU?tab=repositories">全部代码仓库</a>　·　
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=c%2B%2B">C++</a>　·　
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=matlab">MATLAB</a>　·　
  <a href="https://github.com/Haoyi-SJTU?tab=repositories&amp;language=python">Python</a>
</p>

---

<p align="center"><em>越过高山，越过平原，跨过奔腾的黄河长江</em></p>
