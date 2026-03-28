Transmission Tower Bolt Defect Detection Model
Description
This project implements a multi-scale visual detection model for bolt defect status of power transmission towers, based on component segmentation and conditional constraints. It is designed for routine defect detection of 220kV transmission tower bolts, supporting the identification of four statuses: Normal, Loose, Rusted, and Missing. The model aims to improve the efficiency and accuracy of power grid maintenance by automating bolt inspection.

Requirements
Python: >=3.8, <3.12
PyTorch: >=1.8.0
TorchVision: >=0.9.0
Ultralytics: >=8.0.0
NumPy: >=1.21.0 (recommended: 1.23.5)
OpenCV-Python: >=4.5.5
Pillow: >=8.4.0
PyYAML: >=6.0

Author-recommended Environment Installation Steps

Create a new Conda environment
bash：
conda create -n bolts python==3.10.0
conda activate bolts

Install PyTorch
For CUDA 11.8:
bash：
conda install pytorch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 pytorch-cuda=11.8 -c pytorch -c nvidia

For CUDA 12.1:
bash：
conda install pytorch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 pytorch-cuda=12.1 -c pytorch -c nvidia

For CPU Only (no GPU):
bash：
conda install pytorch==2.1.0 torchvision==0.16.0 torchaudio==2.1.0 cpuonly -c pytorch

Resolve potential warnings
Warnings may occur during installation; it is recommended to downgrade the numpy version:
bash：
pip install numpy==1.23.5

Install remaining dependent libraries
Locate the folder where the project.toml file is stored (this file contains the versions of all dependent libraries we need to install).
Open a command prompt (CMD) in this folder, activate the Conda environment, and install the dependencies:
bash：
conda activate bolts
pip install -v -e .

Environment configuration is now complete.

Contributions: Welcome via pull requests. Please ensure code follows the project’s style and includes tests for new features.
Maintainers
Xin Yang: Project maintainer and primary contributor. For questions or support, contact 202516131193t@stu.cqu.edu.cn
