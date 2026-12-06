Supplementary code, figures, and benchmark results accompanying "Tree-Penalized Distance Matrices with Noise: An Application to Constructive TSP Heuristics" by D. A. Aliyev et al.

Repository Contents
1. experiments_R_code_TPN_paper.txt — R script for the main experiments: runs a given constructive heuristic (CI, FI, NI, NN) across multiple trials and restarts on the original distance matrix (D), deterministic tree-penalized matrices (tp), and noisy tree-penalized matrices (tpn), recording tour lengths.
2. auxiliary_R_functions_TPN_paper.txt — Custom R helper functions called by experiments_R_code_TPN_paper.txt (matrix transformations, linkage wrappers, and summary metric calculations).
3. tpn_all_violin_plots.pdf — Violin plots showing the full tour-length distributions for all 36 methods across all 70 symmetric TSP benchmark instances.
4. combined_summary_tpn.csv — Complete summary tables of performance metrics (gap percentiles, w, q, GRR, BRR, GRCV, BRCV) for all 36 methods across all 70 TSP instances.
5. all_tour_lengths.parquet — Raw tour-length distributions for all 36 methods across all 70 TSP instances in Apache Parquet format.
6. optimal_or_near_optimal_variants.csv — All heuristic variant–dataset combinations achieving optimal or near-optimal solutions (optimality gap < 1%).


