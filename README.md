# XAIACE-IO: Explainable AI for Iron Ore Grading

Official implementation of the paper: **"Explainable Artificial Intelligence Driven Automatic Characterization and Exploration of Iron Ores using Reflected Light Microscopic Images"** published in ***The Visual Computer***.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20170673.svg)](https://doi.org/10.5281/zenodo.20170673)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Citation
If you find this research useful, please cite our work:
```bibtex
@article{Alzakari2026XAIACE,
  title={Explainable Artificial Intelligence Driven Automatic Characterization and Exploration of Iron Ores using Reflected Light Microscopic Images},
  author={Alzakari, Sarah A. and Aljaafari, Mohammed and Saeed, Muhammad Kashif and others},
  journal={The Visual Computer},
  year={2026},
  publisher={Springer},
  doi={10.5281/zenodo.20170673}
}
```

## 🚀 Overview
XAIACE-IO is a multimodal hierarchical feature fusion framework designed for the automated grading of iron ores from Reflected Light Microscopic (RLM) images. It integrates:
* **Feature Extraction**: NASNet, Enhanced CapsNet, and Improved EfficientNet.
* **Fusion**: Attention-based feature fusion module.
* **Classifier**: Convolutional Autoencoder (CAE) with Bayesian-optimized hyperparameters.
* **Explainability**: Score-CAM and feature map visualizations for geological interpretability.

## 📁 Dataset
The dataset used in this study is the **Iron Ore Image Data** (Reflected Light Microscopic Images), which is publicly available on Mendeley Data:
🔗 [Dataset Link (Mendeley Data)](https://data.mendeley.com/datasets/6hp82tsb8g/2)

## 🛠️ Installation & Setup
1. **Clone the repository**:
   ```bash
   git clone https://github.com/rakanalanazi2000-tech/Iron-Ore-XAI-Characterization.git
   cd Iron-Ore-XAI-Characterization
   ```
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## 📊 Usage
The core logic is contained within the `code.ipynb` notebook. It covers:
1. **Data Preprocessing**: NLM Denoising, CLAHE, and Illumination Correction.
2. **Model Training**: Bayesian Optimization for hyperparameter search.
3. **Evaluation**: Classification reports, ROC/PR curves, and Ablation studies.
4. **XAI Visualization**: Generation of Score-CAM heatmaps.

## 💎 Industrial Value
* **Efficiency**: Low FLOPs and inference time (<2ms) suitable for real-time edge deployment in mining sites.
* **Transparency**: Score-CAM helps geologists verify the model's focus on key mineral textures.
* **Robustness**: High performance across dual magnifications (10x and 20x).

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
