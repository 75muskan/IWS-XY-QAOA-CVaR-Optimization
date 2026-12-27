⚛️ Accelerating Iterative Warm-Start XY-QAOA via CVaR and Rank-Based Probability Updates




[!IMPORTANT]
Core Research Takeaway: Extending the future research directions proposed by Bucher et al. (2026) (arXiv:2604.02083), this work replaces standard Boltzmann-weighted expectation updates in Iterative Warm-Start XY-QAOA with CVaR (\(\alpha=0.2\)) and Rank-Based elite selection rules. Across 12-qubit constrained Max-3-Cut benchmarks, our proposed methods achieve up to a 3.8× improvement in mean best energy (-0.0496 → -0.1878) while completely eliminating sensitivity to the inverse-temperature (\(\beta _{T}\)) hyperparameter.

📊 Benchmark Results & Visual Comparison

All update strategies were evaluated on 12-qubit constrained Max-3-Cut instances (\(N=4\) nodes, \(k=3\) partitions) across 5 independent random seeds over 15 IWS rounds (\(M=100\) shots/iteration):

Update Strategy	Hyperparameter Tuning	Mean Best Energy \(\downarrow \)	Global Min Energy \(\downarrow \)	Relative Stability Gain
🔵 Boltzmann Baseline (Bucher et al., 2026)
	High (\(\beta_T, \Delta^{(t)}\))	-0.0496	-0.2338	1.0× (Baseline)
🟠 CVaR Filtering (\(\alpha = 0.2\)) (Proposed)
	Minimal (\(\alpha \))	-0.1197	-0.2338	2.4× Better
🟢 Rank-Based Weighting (Proposed)
	None (Tuning-Free)	-0.1878	-0.2338	3.8× Better

📊 Benchmark Results & Visual ComparisonExport to Sheets

🔄 How the IWS-XY-QAOA Pipeline Works (Architecture Flow)

Show Code
Download diagram SVG

🧪 Experimental Setup & Hyperparameters


🚀 Quick Start (Reproduce in 3 Minutes)

1. One-Click Cloud Execution: Launch the notebook directly in Google Colab using the "Open In Colab" badge at the top of this README.
2. Clone & Run Locally:bash
git clone https://github.com/75muskan/IWS-XY-QAOA-CVaR-Optimization.git
cd IWS-XY-QAOA-CVaR-Optimization
pip install pennylane numpy pandas matplotlib jupyter
jupyter notebook IWS-XY-QAOA-CVaR-Optimization.ipynb
Use code with caution.

📂 Repository Contents

• 📓 IWS-XY-QAOA-CVaR-Optimization.ipynb — Complete Google Colab / Jupyter notebook with quantum circuit definitions, baseline vs. proposed benchmarks, and plotting scripts.
• 📄 Paper_Manuscript.pdf — 2-page IEEE conference-style manuscript (Zenodo DOI: 10.5281/zenodo.25651848).
• 📈 Figure1_Comparison.png — High-resolution convergence comparison plot across IWS iterations.

📖 Citation

If you use this code or benchmark in your research, please cite:
bibtex
@article{verma2026accelerating,
  title={Accelerating Iterative Warm-Start XY-QAOA via CVaR and Rank-Based Probability Updates},
  author={Verma, Muskan},
  journal={Zenodo Preprint},
  year={2026},
  month={December},
  doi={10.5281/zenodo.25651848},
  url={https://doi.org/10.5281/zenodo.25651848}
}
Use code with caution.

👩‍💻 Author & Contact

Muskan Verma
3rd-Year B.Tech in Artificial Intelligence & Machine Learning
Indore Institute of Science and Technology (IIST), Indore, India
