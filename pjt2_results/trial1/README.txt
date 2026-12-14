Experiment 1 - P-EDCA adoption sweep
  config/    run settings, scenario table, build log
  <traffic>/raw/       one CSV per run: L<load>_D1_exp1_<adoption>pct_run<replicate>.csv
                       replicate = (seed index - 1) * runs-per-seed + run   (same replicate = same random traffic
                       at every adoption level, so comparisons are paired)
  <traffic>/logs/      console output of every run
  <traffic>/analysis/  summary_mean_ci.csv, paired_vs_baseline.csv, paired_pedca_vs_legacy.csv, plots, goals_check.txt
  summary/             the three traffic types combined
  failed_runs.txt      empty if every run succeeded
