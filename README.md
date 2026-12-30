<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:052e2b,50:0f766e,100:d99a1e&height=180&section=header&text=TerraWarn&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Camera%20based%20threat%20warning%20for%20off-road%20vehicles&descAlignY=58" alt="TerraWarn" />

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)

**[🚀 Live website](https://nirban-roy.github.io/TerraWarn/)**

</div>

A camera based warning system for off-road vehicles that reports only the obstacles that will be in the way.

## ✨ Features

| | |
|---|---|
| 🌲 **Off-road scenes** | Trails, grass, bushes, rocks and logs |
| 🧭 **Path prediction** | Rolls the path 3 seconds forward in 6 steps |
| 📷 **Camera only motion** | Works out its own movement from two pictures |
| 🚧 **Obstacle finder** | Marks obstacles and their depth |
| ⚠️ **Threat warning** | Reports only what lies near the predicted path |
| ⚖️ **Fair comparison** | Against 5 obstacle finders and 5 path predictors |
| 📦 **Edge version** | 8 bit networks for a small computer |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Camera<br/>pictures"]):::input --> B["Motion<br/>network"]:::process
    B --> C["Path predictor<br/>3 s ahead"]:::process
    A --> D["Obstacle<br/>finder"]:::finder
    D --> E[/"Obstacle regions<br/>and depth"/]:::data
    C --> F{"Near the<br/>path?"}:::decide
    E --> F
    F --> G(["Warning"]):::output
    classDef input fill:#052E2B,stroke:#021917,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#27496D,stroke:#152B45,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef finder fill:#0F766E,stroke:#06403C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#6B8F71,stroke:#3E5C44,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef decide fill:#D99A1E,stroke:#8A5F0A,color:#1F2933,stroke-width:2px,font-weight:bold
    classDef output fill:#D1603D,stroke:#7E2F17,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

You need a web browser and a free [Kaggle](https://www.kaggle.com) account, which gives you a GPU.

**[⬇ Download the code as ZIP](https://github.com/Nirban-Roy/TerraWarn/archive/refs/heads/main.zip)**

### Main model

<img src="figures/run-main-model.svg" alt="1. Get the code: press &lt;&gt; Code ▾ and then Download ZIP . Unzip it. 2. Log in to kaggle.com, press + Create then New Notebook . 3. File → Import Notebook → code/terrawarn.ipynb 4. + Add Input → alessandramaiafreire/tartandrive-partial-dataset 5. Session options: GPU T4 x2 and Internet on 6. Save Version → Save &amp; Run All (Commit) → Save" width="640">

### Comparison models

<img src="figures/run-comparison.svg" alt="1. New Notebook → Import Notebook → code/comparison-models.ipynb 2. Same input and settings, then Save &amp; Run All (Commit)" width="640">

The trained weights are not stored here because of their size. Your own run creates them. Results of a new run can differ slightly.

## 🗂️ Directory structure

```text
TerraWarn/
├── code/
│   ├── comparison-models.ipynb
│   └── terrawarn.ipynb
├── figures/
├── results/
│   ├── obstacle-finders.md
│   └── path-predictors.md
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
