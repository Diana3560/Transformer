
# Transformer 项目

本仓库包含了一个使用 Jupyter Notebook 开发的 Transformer 模型项目的代码。

## 项目描述

本项目实现了一个用于中英文翻译任务的 Transformer 模型以及它的消融实验。它包括数据预处理、模型训练和评估。代码使用 Python 编写，并通过 Jupyter Notebook 进行交互式开发。

## 环境要求

- Python 3.8
- CUDA 12.0
- NVIDIA GPU 

## 安装指南

1. 克隆仓库：
   ```bash
   git clone https://github.com/Diana3560/Transformer.git
   cd Transformer
   ```

2. 安装所需的依赖项：
   ```bash
   pip install -r requirements.txt
   ```

3. 请确保已正确安装 CUDA 和 NVIDIA 驱动程序。

## 运行代码

1. 启动 Jupyter Notebook 服务器：
   ```bash
   jupyter notebook
   ```

2. 在 Jupyter Notebook 界面中打开文件 `src/Transformer.ipynb`。

## 重现结果

要重现结果，可以使用以下命令：
```bash
jupyter notebook src/Transformer.ipynb --seed 43
```
 

## 目录结构

```
Transformer/
├── src/                # 源代码
├── results/            # 训练曲线和结果表格
├── scripts/            # 运行代码的脚本
├── data/               # 数据集文件
├── requirements.txt    # Python 依赖项
├── README.md           # 本文件
```

 