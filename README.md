# From Correlation to Causation: Discovering What exactly drives Student Success


## Project Overview

This project performs **causal discovery** and **causal inference** analysis on the UCI Student Performance dataset (Portuguese students). The goal is to identify causal factors affecting student final grades (G3) and quantify their effects.

### Methodology
1. **Exploratory Data Analysis (EDA)** - Understanding data distributions and relationships
2. **Data Preprocessing** - Handling missing values and encoding categorical variables
3. **Causal Discovery** - Using PC, GES, and NOTEARS algorithms to discover causal relationships
4. **Causal Inference** - Quantifying causal effects using DoWhy library

---

## Dataset Information

**Source:** UCI Machine Learning Repository
**Dataset:** Student Performance Data Set (Portuguese Students)
**Size:** 649 students, 33 features
**Target Variable:** G3 (final grade, 0-20 scale)

**Dataset Location:** `data/student-por.csv`


### Software Requirements
- **Python:** 3.11.9 (mandatory requirement)
- **Jupyter:** Jupyter Notebook (preferably in VS code) - I executed in VS code

---

## Installation Instructions

### Step 1: Extract the Project

Extract the ZIP file to your desired location
**Expected folder structure:**
```
student-causal-discovery/
├── data/
│   └── student-por.csv
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_causal_discovery.ipynb
│   └── 04_causal_inference.ipynb
├── results/
│   ├── figures/
│   ├── pc/
│   ├── ges/
│   └── notears/
├── requirements.txt
└── README.md
```

### Step 2: Create Virtual Environment (mandatory)
Open the VS code terminal and run the following
```bash
python -m venv venv_name
venv_name\Scripts\activate
```
**You should see:** `(venv)` prefix in your terminal.
![venv activation](screenshots\venv_activation.png)

Possible errors:
- If your powershell is blocking your script execution, execute the below command
![venv activation error](screenshots\scripterror.png)

```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```


### Step 3: Install Graphviz (System Package - REQUIRED)

**Graphviz is required for generating causal graph visualizations.**

#### Windows:
1. Download Graphviz installer from: https://graphviz.org/download/
2. Download the stable release: `graphviz-X.X.X-win64.exe`
3. Run the installer
4. **IMPORTANT:** During installation, check "Add Graphviz to system PATH"
5. Restart your terminal/VS Code after installation

**Verify installation:**
```bash
dot -V
# Should output: dot - graphviz version X.X.X
```

![Graphviz verify](screenshots\graphviz_verify.png)

**If "dot" command not found:**
- Add Graphviz to PATH manually:
  - Find installation directory (usually `C:\Program Files\Graphviz\bin`)
  - Add to System Environment Variables → Path
  - Restart terminal

#### macOS:
```bash
brew install graphviz
```

#### Linux (Ubuntu/Debian):
```bash
sudo apt-get install graphviz graphviz-dev
```

### Step 4: Install Python Dependencies

```bash
pip install -r requirements.txt
```
![Requirements install](screenshots\req.png)

- Installation might take some time
- Sometimes you might encounter a timeout error due to network issues, please check your internet and re execute the command for successful installation

### Step 5: Install NOTEARS

NOTEARS needs to be installed separately from GitHub:

- Install git and add it to your path

```bash
pip install git+https://github.com/xunzheng/notears.git
```
![Notears install](screenshots\notearsinstall.png)
**Note:** If you encounter issues with NOTEARS installation, the project will still run - NOTEARS is only used in notebook 03.



### Run All Notebooks Sequentially

Each notebook depends on outputs from previous ones.
- install jupyter and python extensions in vs code
- In each notebook choose kernel on top right
![kernel](screenshots\choosevenv.png)

### Notebook 01: Exploratory Data Analysis

![EDA run](screenshots\EDA.png) 
- Click on Run all
**File:** `01_data_exploration.ipynb`   
**Outputs:**
- Correlation heatmap → `results/figures/summary/correlation_heatmap.png`
- Distribution plots → `results/figures/numerical/`, `results/figures/nominal`, `results/figures/ordinal`

**Key Finding:** G2 strongly correlates with G3 (r=0.92), masking root causes.

### Notebook 02: Data Preprocessing
![Preprocess run](screenshots\preprocess.png) 
- Click on Run all
**File:** `02_preprocessing.ipynb`  
**Outputs:**
- `full_data.csv` - All 33 features including G1, G2, G3
- `root_data.csv` - 31 features excluding G1, G2 (only G3)

**Why two datasets?** Intermediate grades mask root causes schools can intervene on.

### Notebook 03: Causal Discovery
![discovery run](screenshots\discovery.png) 
- After executing first cell, restart kernel
- then click on run all
**File:** `03_causal_discovery.ipynb`  
**Outputs:**
- PC graphs → `results/pc/graph_full.png`, `results/pc/graph_root.png`
- GES graphs → `results/ges/graph_full.png`, `results/ges/graph_root.png`
- NOTEARS graphs → `results/notears/graph_full.png`, `results/notears/graph_root.png`
- Summary statistics for each algorithm


### Notebook 04: Causal Inference
![inference run](screenshots\inference.png) 
- Click on Run all

**File:** `04_causal_inference.ipynb`  
**Outputs:**
- Average Treatment Effects (ATEs) with p-values

## Expected Results

### Causal Discovery Results

**High Confidence Causal Factors (2/3 algorithms agree):**
- `studytime → G3` - Study time increases final grade
- `Dalc → G3` - Workday alcohol consumption decreases final grade

### Causal Inference Results

**Average Treatment Effects:**
- One unit increase in weekday alcohol leads to -0.615 point change in final grade
- One unit increase in study time leads to 0.884 point change in final grade

---

