# 🚀 Foundational AI Engineering: Mathematics & Core Frameworks

Welcome to my AI core engineering and mathematical foundations repository. This project showcases structured implementations, coding challenges, and pipeline optimizations built from scratch using **NumPy, Matplotlib, Pandas, and Linear Algebra**. 

This repository serves as a portfolio highlighting my readiness for AI engineering roles and scalable startup workloads.

---

## 🏗️ Repository Architecture

```text
Linear_Algebra_Learning/
│
├── numpy/                                  # High-Performance Computing & Math Core (01–13)
│   ├── 01_numpy_newaxis_vector_dimensions.py
│   ├── 02_linear_algebra_determinants_and_svd.py
│   ├── 03_numpy_boolean_masking_where_and_relu.py
│   ├── 04_numpy_indexing_slicing_and_fancy_selection.py
│   ├── 05_linear_algebra_matrix_transformations_and_norms.py
│   ├── 06_numpy_internal_memory_layout_and_strides.py
│   ├── 07_numpy_conditional_search_and_coordinate_unraveling.py
│   ├── 08_numpy_manual_stride_traversal_using_ctypes.py
│   ├── 09_numpy_dot_and_cross_product.py
│   ├── 10_numpy_cramers_rule.py
│   ├── 11_change_of_basis.py
│   ├── 12_numpy_eigenvalues_eigenvectors.py
│   └── 13_numpy_gram_schmidt_orthogonalization.py
│
├── projects/                               # End-to-End NumPy & Linear Algebra Pipelines (01–08)
│   ├── 01_movie_recommendation_system_cosine_similarity.py
│   ├── 02_mini_ml_pipeline_relu_scaling_forward_pass.py
│   ├── 03_batch_normalization_and_outlier_detection.py
│   ├── 04_cv_bounding_box_cropper_and_batch_flattener.py
│   ├── 05_gaussian_matrix_outliers_coordinate_mapper.py
│   ├── 06_numpy_distance_matrix_and_routing_logic.py
│   ├── 07_neural_network_layer_engine.py
│   └── 08_matrix_calculator.py
│
├── movie_recommendation_analysis.png       # ML recommendation analytical output graph
├── vector_class_from_scratch_with_oops.py  # Pure Python vector class implementation
└── vectors.ipynb                           # Vector operations exploration notebook
```

> **Note:** `matplotlib/` and `numpy/100_numpy_challenges/` have been moved to [`../../01_Python_Libraries/`](../../01_Python_Libraries/).

---

## 🌟 Featured Core Implementations

### 🤖 1. End-to-End Recommendation Engine
* **Location:** `projects/01_movie_recommendation_system_cosine_similarity.py`
* **Concepts:** Feature engineering, Min-Max normalization, multi-label categorical grouping, and Vector Space Modeling using `scikit-learn` Cosine Similarity.
* **Outcome:** Recommends the highest matching items based on user consumption historical indices and outputs an analytical performance dashboard (`movie_recommendation_analysis.png`).

### 🚚 2. Greedy TSP Route Optimizer
* **Location:** `../../01_Python_Libraries/matplotlib/05_delivery_route_optimizer_greedy_algo.py` & `projects/06_numpy_distance_matrix_and_routing_logic.py`
* **Concepts:** Euclidean Distance Matrices, Linear Dependency validation, and nearest-neighbor search logic.
* **Outcome:** Simulates an industry-grade path routing mechanism, rendering dynamic directional spatial arrow traces on top of custom heatmaps.

### 🧠 3. Advanced Low-Level Memory Manipulation
* **Location:** `numpy/08_numpy_manual_stride_traversal_using_ctypes.py`
* **Concepts:** Memory layout strides, C-types execution, and hardware byte-offset calculation formulas.
* **Outcome:** Manually extracts exact cell indices from raw hardware memory addresses without standard Python frameworks, replicating low-level tensor engine optimization mechanisms.

### 🧠 4. NumPy Neural Network Layer Engine & Dashboard
* **Location:** `projects/07_neural_network_layer_engine.py`
* **Concepts:** Linear Transformations ($X \cdot W$), Matrix Dimension Alignment ($3\times4 \cdot 4\times5 \rightarrow 3\times5$), non-linear ReLU Activation execution via vectorized logic, and complex layout orchestration using `subplot2grid`.
* **Outcome:** Simulates a deep learning hidden layer's forward pass from scratch, mapping input distributions, weights tensors, and activated outputs onto a unified matrix-visualization dashboard.

---

## 🛠️ Tech Stack & Theoretical Competencies
* **Languages:** Python (Object-Oriented Programming, C-types hardware bindings)
* **Mathematical Concepts:** Singular Value Decomposition (SVD), Matrix Multiplications ($A \otimes B$), Geometric Coordinate Mapping, Determinants, L2 Euclidean Norms, Gaussian Normal Distributions, and Z-Score Standard Normal Distributions.
* **Framework Mastery:** Vectorized Matrix Logic (NumPy), Functional Interface Data Rendering (Matplotlib), Relational Data Structures (Pandas), Spatial Arrays Similarity Metrics (Sklearn).

---
*Maintained with absolute structural hygiene for production deployment scenarios.*
