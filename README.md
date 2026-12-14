![Soumo Roy: robotics and computer vision](https://github.com/user-attachments/assets/8621d77b-ad15-4adb-bb9b-b99b0ca45992)
 
## Hi, I'm Soumo 👋
 
I build perception for robots: detecting, segmenting and tracking things in camera images and LiDAR point clouds, then getting those models to run in real time on the robot itself.
 
I'm a **Research Assistant at the Robotics Research Center, IIIT Hyderabad**, working with Dr. Madhava Krishna.
 
- 🔭 **Now:** LiDAR + multi-camera perception and automatic 3D annotation for an assistive smart-wheelchair platform
- 🌱 **Exploring:** making vision models fast and light enough to run on edge hardware (ONNX, TensorRT, Jetson)
- 🤝 **Open to:** collaborating on open-source robotics and AI/ML research, so feel free to reach out
 
## 🛠️ Featured projects
 
### [MSALT](https://github.com/LiDAR-Motion-Segmentation/MSALT): Multi-Sensor Annotation & Labelling Tool
An open-source tool for labelling camera images and LiDAR point clouds side by side. It projects 3D points onto 2D frames (and back), segments objects in one click with SAM 2, and carries labels forward through a sequence so whole recordings can be annotated up to 10× faster.
 
`Python` · `SAM 2` · `YOLO` · `LiDAR–camera fusion` · `Docker`
 
### [baseline-scripts](https://github.com/LiDAR-Motion-Segmentation/baseline-scripts): 3D auto-annotation pipeline for moving people
A data engine that turns raw ROS bags from a wheelchair into labelled point-cloud datasets (SemanticKITTI format) for motion segmentation. It tracks people across five Intel RealSense cameras, lifts 2D masks into 3D, fits oriented 3D boxes, and runs in real time on an NVIDIA Jetson Orin NX.
 
`ROS 1/2` · `YOLOv8` · `SAM 2` · `ByteTrack / BoT-SORT` · `ONNX + TensorRT`
 
### [MetricVision](https://github.com/MR-project-1/MetricVision): stereo visual odometry for the wheelchair
Stereo VO for the wheelchair's two RealSense cameras, running live as a ROS 2 package and offline on recorded bags, KITTI and EuRoC. It compares a classical front end (FAST/ORB + KLT) with learned ones (SuperPoint / ALIKED + LightGlue, MASt3R) on a shared rigid-rig bundle-adjustment back end, with loop closure in GTSAM. [Project page →](https://mr-project-1.github.io/MetricVision/)
 
`ROS 2` · `Stereo VO` · `SuperPoint + LightGlue` · `GTSAM` · `OpenCV`
 
## 🌍 Open source
 
- **[Gazebo](https://github.com/gazebosim):** one of the top 20 contributors (19th) to the [Gazebo Jetty Tutorial & Test Party](https://discourse.openrobotics.org/t/gazebo-jetty-released/50349)
 
## 📄 Publications
 
**Adaptive Robotic Manipulator Simulation for Enhanced Feeding and Drinking Assistance**  
**Soumo Roy**, Joel Viju, Budhaditya Bhattacharyya · *IEEE INDICON 2024* · [Paper](https://ieeexplore.ieee.org/abstract/document/10958301/)
 
## 🧰 Tech stack
 
**Languages**  
![Python](https://img.shields.io/badge/-Python-05122A?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/-C%2B%2B-05122A?style=flat&logo=cplusplus&logoColor=white)
 
**Vision & ML**  
![PyTorch](https://img.shields.io/badge/-PyTorch-05122A?style=flat&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/-OpenCV-05122A?style=flat&logo=opencv&logoColor=white)
![Hugging Face](https://img.shields.io/badge/-Hugging_Face-05122A?style=flat&logo=huggingface&logoColor=white)
![ONNX](https://img.shields.io/badge/-ONNX-05122A?style=flat&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/-TensorRT-05122A?style=flat&logo=nvidia&logoColor=white)
 
**Robotics & Systems**  
![ROS](https://img.shields.io/badge/-ROS_%2F_ROS_2-05122A?style=flat&logo=ros&logoColor=white)
![NVIDIA Jetson](https://img.shields.io/badge/-Jetson-05122A?style=flat&logo=nvidia&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-05122A?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-05122A?style=flat&logo=linux&logoColor=white)
 
## 📫 Connect
 
<p align="left">
  <a href="https://www.linkedin.com/in/soumo-roy/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge" alt="LinkedIn" height="28"/></a>
  <a href="mailto:soumoroy09@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" height="28"/></a>
  <a href="https://s0um0r0y.github.io/"><img src="https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" height="28"/></a>
</p>
 
