# SCB 行为检测研究

> 学生课堂行为检测研究合集（YOLOv7 + Biformer 等 8 个子模块）

## 简介
学生课堂行为检测（SCB-dataset）研究合集：YOLOv7 + Biformer 检测、行为相似度计算、评估方法、yolo-gradcam、yolo2ava、行为集中度分析等子模块。

## 功能与内容
- YOLOv7 + Biformer 行为检测
- Behavior-Similarity-Calculation 行为相似度计算
- Student_Behavioral_Concentration_Analysis 行为集中度分析
- yolo-gradcam 可视化与 yolo2ava 转换

## 技术栈
Python、PyTorch、YOLOv7

## 目录结构
```text
scb-behavior-detection/
├── Behavior-Similarity-Calculation/
├── EvaluationMethod/
├── FPS_IOU_png2jpg_yaml/
├── SCB_extend_ava/
├── Student_Behavioral_Concentration_Analysis/
├── yolo-gradcam/
├── yolo2ava/
├── YOLOv7+Biformer/
├── .gitignore
├── README.md
```

## 运行说明
各子模块按自身说明安装依赖运行

## 备注
已剔除模型权重与数据集。
本仓库由本地项目整理后上传：已剔除 node_modules、虚拟环境、构建产物、模型权重、数据库等大文件，敏感配置（.env、API Key、口令）已移除或脱敏。
