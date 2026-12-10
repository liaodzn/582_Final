# 582 Final Project

Setup Instructions

1. Clone the repository and move into the project folder.

   git clone <your-repo-url>
   cd <your-repo-name>

2. Create a virtual environment.

   python -m venv .venv

3. Activate the virtual environment.

   On macOS or Linux:
   source .venv/bin/activate

   On Windows (Command Prompt):
   .venv\Scripts\activate

   On Windows (PowerShell):
   .venv\Scripts\Activate.ps1

4. Upgrade pip.

   python -m pip install --upgrade pip

5. Install the required packages.

   pip install -r requirements.txt

## Contributions

**Modeling**

- **Daniel Liao:** Set up the repository, the Kaggle data and the data loader (`src/load_data.py`). Built the baseline logistic regression models and analyzed the data and the C hyperparameter (`notebooks/logistic.ipynb`).
- **Santiago Gutierrez:** Continued the baseline work with SVM and perceptron models on the protein data (`notebooks/logistic.ipynb`).
- **Alex Jung:** Combined the RNA and protein data to build the fusion models and the final late-fusion model, using leave-one-donor-out validation (`src/fusion.py`, `notebooks/fusion.ipynb`).

**Analysis after the Test Set 1 labels were released**

- **Alex Jung:** Performance per cell type, with per-class precision, recall, F1 and a confusion matrix (`notebooks/test1_evaluation.ipynb`).
- **Santiago Gutierrez:** Where the model struggles and why, including confused cell types and donor and time point effects (`notebooks/error_analysis.ipynb`).
- **Daniel Liao:** What the model relies on, including key proteins and genes, known markers and which modality matters for each cell type (`notebooks/model_explainability.ipynb`).

**Presentation:** Each of us made 2 of the 6 slides.
