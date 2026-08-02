# TensorTonic

A collection of solved machine learning math problems — linear algebra, calculus, probability & statistics, and optimization — with clean, well-documented Python implementations and explanations.

## 🎯 Purpose

TensorTonic is a practice and reference repository for building deep intuition around the mathematics behind machine learning. Each problem is solved from first principles (using NumPy) and, where useful, cross-checked against standard libraries (PyTorch/scikit-learn) to verify correctness.

## 📂 Repository Structure

```
TensorTonic/
├── linear-algebra/
│   ├── matrix-operations/
│   ├── eigenvalues-eigenvectors/
│   ├── svd/
│   └── vector-spaces/
├── calculus/
│   ├── derivatives/
│   ├── partial-derivatives/
│   ├── gradients/
│   └── chain-rule/
├── probability-statistics/
│   ├── distributions/
│   ├── bayes-theorem/
│   ├── expectation-variance/
│   └── hypothesis-testing/
├── optimization/
│   ├── gradient-descent/
│   ├── convex-optimization/
│   ├── lagrange-multipliers/
│   └── newtons-method/
├── ml-algorithms-from-scratch/
│   ├── linear-regression/
│   ├── logistic-regression/
│   ├── neural-networks/
│   └── pca/
├── notebooks/
│   └── (Jupyter notebooks with step-by-step derivations)
├── utils/
│   └── (shared helper functions)
├── tests/
│   └── (unit tests for implementations)
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/sameersingh1106/TensorTonic.git
cd TensorTonic
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Running an Example

```bash
python linear-algebra/matrix-operations/matrix_inverse.py
```

Or explore a notebook:

```bash
jupyter notebook notebooks/gradient_descent_explained.ipynb
```

## 🧩 Problem Format

Each solved problem follows this structure:

```
problem_name/
├── problem.md        # Problem statement
├── solution.py        # Solution implementation
├── explanation.md     # Step-by-step mathematical breakdown
└── test_solution.py   # Verification / unit tests
```

## 🛠️ Tech Stack

- **NumPy** — core numerical computation
- **SciPy** — advanced math & optimization routines
- **Matplotlib** — visualizing functions, gradients, distributions
- **Jupyter** — interactive derivations
- **pytest** — testing correctness of implementations

## 📖 Topics Covered

| Category | Topics |
|---|---|
| Linear Algebra | Matrix ops, eigen decomposition, SVD, vector spaces |
| Calculus | Derivatives, gradients, chain rule, partial derivatives |
| Probability & Statistics | Distributions, Bayes' theorem, expectation, hypothesis testing |
| Optimization | Gradient descent, convex optimization, Lagrange multipliers |
| ML from Scratch | Linear/logistic regression, neural nets, PCA |

## 🤝 Contributing

Contributions are welcome! To add a new solved problem:

1. Fork the repo
2. Create a folder under the relevant category
3. Add `problem.md`, `solution.py`, `explanation.md`, and `test_solution.py`
4. Open a pull request

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sameer Singh**
GitHub: [@sameersingh1106](https://github.com/sameersingh1106)
