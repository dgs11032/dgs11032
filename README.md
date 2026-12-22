<h1 align="center">Hi, I'm Yerim Kim 👋</h1>

<p align="center">
  <strong>Spatial Algorithms · Machine Learning · Medical Imaging</strong>
</p>

<p align="center">
  Computer Software Engineering @ Hanyang University
</p>

<p align="center">
  <a href="mailto:dgs11032@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/dgs11032">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

## About Me

I'm an undergraduate student in Computer Software Engineering at Hanyang University, interested in algorithms, machine learning, and data-intensive applications.

I enjoy understanding how algorithms behave under different conditions, implementing them in code, and evaluating their performance through reproducible experiments.

My recent work includes spatial indexing for 3D point clouds, medical image classification and segmentation, and collaborative automotive applications.

## Featured Projects

### 01. [Adaptive Spatial Query Engine](https://github.com/dgs11032/Adaptive-Spatial-Query-Engine)

**Spatial Indexing · Computational Geometry · Performance Engineering**

Developed a workload-aware 3D spatial query engine as part of a collaborative liver CT research project.

I implemented spatial indexing algorithms and an adaptive selection strategy to investigate how query characteristics affect search performance.

- Implemented KD-trees, spatial hashing, and octrees.
- Supported nearest-neighbor, KNN, radius, and range queries.
- Developed reusable spatial indexes and cost-aware backend selection.
- Validated query correctness against exhaustive search.

| Benchmark | Result |
|---|---|
| Reference points | 4,096 |
| Query centers | 64 |
| Small-radius search | KD-tree · **1.974 ms** |
| Large-radius search | Spatial hashing · **4.896 ms** |
| Automated tests | **169 passed** |

The fastest fixed index changed with the search radius. The adaptive selector missed the faster KD-tree at the smaller radius, identifying an opportunity to improve the cost model.

<sub>Synthetic point-cloud benchmark on macOS. Median latency per batch, including index construction.</sub>

`Python` `NumPy` `SciPy` `KD-Tree` `Octree` `Spatial Hashing` `pytest`

[Repository →](https://github.com/dgs11032/Adaptive-Spatial-Query-Engine) · [Benchmark Analysis →](https://github.com/dgs11032/Adaptive-Spatial-Query-Engine/blob/main/docs/selection.md)

---

### 02. [Brain MRI Reliability Analysis](https://github.com/dgs11032/Brain-MRI-Reliability-Analysis)

**Computer Vision · Model Reliability · Uncertainty Quantification**

Investigated when brain tumor segmentation models fail and whether prediction uncertainty can help identify unreliable regions.

- Compared seven segmentation models and five classification models.
- Audited dataset splits for duplicate images and potential data leakage.
- Evaluated robustness under six synthetic perturbations.
- Built an interactive platform for inspecting segmentation masks and uncertainty maps.

| Evaluation | Result |
|---|---:|
| Classification · Validation Macro-F1 | **0.9649** |
| Segmentation · Test Mean Dice | **0.8585** |
| Segmentation · Test Mean IoU | **0.7851** |
| Pixel-level error detection · AUROC | **0.8794** |
| Robustness evaluations | **6,960** |

Gaussian noise caused the largest observed performance drop, reducing mean Dice from 0.8585 to 0.5407.

<sub>Classification and segmentation were evaluated on separate research datasets.</sub>

`Python` `PyTorch` `Computer Vision` `FastAPI` `React` `TypeScript` `AWS SageMaker`

[Repository →](https://github.com/dgs11032/Brain-MRI-Reliability-Analysis)

---

### 03. [Chest X-ray Pneumonia Classification](https://github.com/dgs11032/CXR-Classification)

**Deep Learning · Image Classification · Experiment Design**

Conducted a three-class chest X-ray classification study to investigate the impact of model architecture, training strategies, and feature representations.

- Compared loss functions and learning strategies.
- Evaluated different model architectures and feature representations.
- Investigated classification errors and model behavior.
- Selected RAD-DINO fine-tuning based on validation performance.

| Evaluation | Result |
|---|---|
| Classification task | Three-class classification |
| Selected model | RAD-DINO fine-tuning |
| Validation Macro-F1 | **0.8428** |

`Python` `Deep Learning` `CNN` `RAD-DINO` `Computer Vision`

[Repository →](https://github.com/dgs11032/CXR-Classification)

> Medical imaging projects are intended for research and education. Reported metrics reflect the evaluation conditions documented in each repository.

## Team Projects

<table>
  <tr>
    <td width="40%" valign="middle">
      <a href="https://github.com/kse27/Manner-VOLT">
        <img src="https://raw.githubusercontent.com/kse27/Manner-VOLT/main/docs/screenshots/1-match.png" width="100%" alt="Manner-VOLT charging coordination application" />
      </a>
    </td>
    <td width="60%" valign="top">
      <strong>Manner-VOLT · 매너볼트</strong><br />
      <sub>Hyundai Pleos Connect · 2026</sub>
      <p>An EV-charging coordination application that estimates charging completion and departure times, shares availability, and detects vehicle departure using vehicle data.</p>
      <code>Kotlin</code> <code>Jetpack Compose</code> <code>Pleos Vehicle SDK</code>
      <br /><br />
      <a href="https://github.com/kse27/Manner-VOLT">Team repository →</a>
    </td>
  </tr>
  <tr>
    <td width="40%" valign="middle">
      <a href="https://github.com/kse27/Taxi-Talk">
        <img src="https://raw.githubusercontent.com/kse27/Taxi-Talk/main/docs/screenshots/1_정차_상황판.png" width="100%" alt="Taxi-Talk multilingual in-car assistant" />
      </a>
    </td>
    <td width="60%" valign="top">
      <strong>Taxi-Talk</strong><br />
      <sub>Hyundai Pleos Connect · 2026</sub>
      <p>A multilingual in-car assistant that translates conversations between taxi drivers and passengers and provides contextual notices based on vehicle and navigation data.</p>
      <code>Kotlin</code> <code>Android</code> <code>Pleos SDK</code> <code>ML Kit</code>
      <br /><br />
      <a href="https://github.com/kse27/Taxi-Talk">Team repository →</a>
    </td>
  </tr>
</table>

## Education & Activities

| Organization | Experience |
|---|---|
| **Hanyang University** | Undergraduate, Computer Software Engineering |
| **SKKU × AWS AI Campus** | Biohealthcare AI and cloud computing training |
| **ALOHA** | Algorithm study club · Mentee, Mentor and HR Lead |
| **HUHS** | Flutter development study group |

### Certifications

- Advanced Data Analytics Semi-Professional (ADsP)
- SQL Developer (SQLD)

### Additional Exploration

- **AWS HealthImaging** — Exploring cloud-based medical imaging workflows through AWS sample applications. [My fork →](https://github.com/dgs11032/aws-healthimaging-samples) · [Original samples →](https://github.com/aws-samples/aws-healthimaging-samples)

## Tech Stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-111827?style=for-the-badge&logo=python&logoColor=FFD43B" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-111827?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Kotlin-111827?style=for-the-badge&logo=kotlin&logoColor=A78BFA" alt="Kotlin" />
  <img src="https://img.shields.io/badge/SQL-111827?style=for-the-badge&logo=postgresql&logoColor=60A5FA" alt="SQL" />
</p>

**Machine Learning & Data**

<p>
  <img src="https://img.shields.io/badge/PyTorch-111827?style=for-the-badge&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
  <img src="https://img.shields.io/badge/NumPy-111827?style=for-the-badge&logo=numpy&logoColor=4DABCF" alt="NumPy" />
  <img src="https://img.shields.io/badge/SciPy-111827?style=for-the-badge&logo=scipy&logoColor=8CAAE6" alt="SciPy" />
  <img src="https://img.shields.io/badge/Pandas-111827?style=for-the-badge&logo=pandas&logoColor=E879F9" alt="Pandas" />
  <img src="https://img.shields.io/badge/Scikit--learn-111827?style=for-the-badge&logo=scikitlearn&logoColor=F7931E" alt="Scikit-learn" />
</p>

**Application Development**

<p>
  <img src="https://img.shields.io/badge/FastAPI-111827?style=for-the-badge&logo=fastapi&logoColor=00D1B2" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-111827?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Android-111827?style=for-the-badge&logo=android&logoColor=3DDC84" alt="Android" />
</p>

**Cloud & Development Tools**

<p>
  <img src="https://img.shields.io/badge/AWS-111827?style=for-the-badge&logoColor=FF9900" alt="AWS" />
  <img src="https://img.shields.io/badge/SageMaker-111827?style=for-the-badge" alt="SageMaker" />
  <img src="https://img.shields.io/badge/Git-111827?style=for-the-badge&logo=git&logoColor=F05032" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-111827?style=for-the-badge&logo=github&logoColor=FFFFFF" alt="GitHub" />
  <img src="https://img.shields.io/badge/pytest-111827?style=for-the-badge&logo=pytest&logoColor=0A9EDC" alt="pytest" />
</p>

---

<p align="center">
  <strong>Yerim Kim</strong><br />
  Seoul, Republic of Korea<br /><br />
  <a href="mailto:dgs11032@gmail.com">dgs11032@gmail.com</a>
</p>
