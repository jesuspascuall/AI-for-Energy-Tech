# AI for Energy Technology: Exercises

Two machine-learning projects on lithium-ion batteries. Both ask how much of a cell's lifetime can be predicted before it has aged: Exercise 1 uses the formation process, and Exercise 2 uses the first charge/discharge cycles.

| | [Exercise 1](Exercise%201/) | [Exercise 2](Exercise%202/) |
|---|---|---|
| **Question** | Will a cell have a long or a short cycle life? | How many cycles will a cell last? |
| **Task** | Classification (`good` / `bad`) | Regression (cycles) |
| **Input** | Formation data of 40 cells | Cycles 1 to 100 (or fewer) of 139 cells |
| **Models** | k-nearest neighbours | Linear regression, elastic net, random forest, gradient boosting, SVR, neural network |
| **Main result** | About 80 % accuracy, below the 93–95 % of a rule that only looks at the formation protocol | About 13 % error with one voltage feature, 11 % with gradient boosting |

## Repository structure

Both exercises follow the same layout:

```
.
├── README.md                 This file
├── requirements.txt          Python packages for both exercises
├── .gitignore
├── Exercise 1/
│   ├── README.md             Project description, approach and results
│   ├── exercise1.ipynb       All the code
│   ├── intro/                Project documentation
│   ├── datasets/             Input data
│   ├── outputs/              Generated tables, with the figures in outputs/figures/
│   └── presentation/         Slides
└── Exercise 2/
    ├── README.md
    ├── exercise2.ipynb
    ├── intro/
    ├── datasets/
    ├── outputs/
    └── presentation/
```

## The exercises

### Exercise 1: Battery quality classification from formation data

Formation is the first charging of a new cell, done at the factory. The project extracts 49 features from it and classifies each cell as long-lived or short-lived. The main difficulty is that the data mix two formation protocols that almost determine the label, so the analysis focuses on finding signal that does not simply reveal the protocol. [Read more](Exercise%201/README.md)

### Exercise 2: Battery cycle life prediction from the first cycles

The project predicts the number of cycles a cell will last from 45 features of its first 100 cycles. It compares linear and non-linear models, tests them on groups of cells not seen in training, and measures how few cycles are enough. [Read more](Exercise%202/README.md)

## Getting started

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Open the notebook of an exercise in Jupyter or VS Code and run all cells. Each notebook must run from its own folder, which is the default in both programs.

The Exercise 1 data are included. The Exercise 2 data are not: see [its README](Exercise%202/README.md#data) for the files to add.
