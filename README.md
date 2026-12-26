Accelerating Iterative Warm-Start XY-QAOA via CVaR and Rank-Based Probability Updates




📌 Overview

This repository contains the official simulation code and experimental benchmarks for our research paper:
"Accelerating Iterative Warm-Start XY-QAOA via CVaR and Rank-Based Probability Updates" by Muskan Verma (Indore Institute of Science and Technology, India).
Building directly upon the future research directions proposed by Bucher et al. (2026) (arXiv:2604.02083v2), this project replaces the standard Boltzmann-weighted probability update rule in Iterative Warm-Start XY-QAOA (IWS-QAOA) with two deterministic, hyperparameter-free selection strategies:
1. Conditional Value-at-Risk (CVaR) Filtering (α = 0.2): Retains only the top 20% lowest-energy measurement bitstrings to update the warm-start state distribution.
2. Rank-Based Probability Weighting: Assigns inverse-rank weights (\(w_r = \frac{1}{r+1}\)) to sorted samples, eliminating sensitivity to the inverse temperature hyperparameter (\(\beta _{T}\)).

📊 Key Results (12-Qubit Constrained Max-3-Cut)

We benchmarked all three update rules across 5 independent random seeds over 15 IWS iterations (M = 100 shots per iteration):

Update Method	Mean Best Energy (Lower = Better)	Best Energy Found	Improvement over Baseline
Boltzmann Baseline (Bucher et al., 2026)
	-0.0496	-0.2338	—
CVaR (α=0.2, Proposed)
	-0.1197	-0.2338	2.4x
Rank-Based (Proposed)
	-0.1878	-0.2338	3.8x

📊 Key Results (12-Qubit Constrained Max-3-Cut)Export to Sheets

🛠️ Installation & Usage


1. Clone the Repository

bash
git clone https://github.com/your-username/IWS-XY-QAOA-CVaR.git
cd IWS-XY-QAOA-CVaR
Use code with caution.

2. Install Dependencies

bash
pip install pennylane numpy pandas matplotlib
Use code with caution.

3. Run the Experiment

You can run the complete comparison script (experiment.py) or open the Jupyter/Colab notebook (IWS_QAOA_Benchmark.ipynb):
bash
python experiment.py
Use code with caution.

📂 Repository Structure

Show Code
Download diagram SVG

📚 References & Acknowledgment

• Primary Reference: D. Bucher, M. Janetschek, M. Poppel, J. Stein, C. Linnhoff-Popien, and S. Feld, "Constrained Quantum Optimization via Iterative Warm-Start XY-Mixers," arXiv:2604.02083v2 [quant-ph], July 2026.
• CVaR Optimization: P. K. Barkoutsos et al., "Improving Variational Quantum Optimization using CVaR," Quantum, vol. 4, p. 256, 2020.

👩‍💻 Author

Muskan Verma
B.Tech in Artificial Intelligence & Machine Learning
Indore Institute of Science and Technology, Indore, India
• 📧 Email: your-email@example.com
