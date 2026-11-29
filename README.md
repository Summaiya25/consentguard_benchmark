# ConsentGuard benchmark

Benchmark for "ConsentGuard: Provenance-Driven Image Security for AI Ingestion".

## What it does
Signs JPEGs with c2patool, runs 11 scenarios (5 policy, 5 adversarial),
times each stage, and writes raw_timings.csv.

## Run (Google Colab, T4 GPU runtime)
1. Install Rust and c2patool 0.29.0 (cargo install c2patool).
2. Set the C2PATOOL environment variable to the binary path.
3. Run the script consentguard_benchmark_v2.py.

## Files
- raw_timings.csv: every timing used in the paper
- table_*.csv: summary tables
- fig_*.png: figures
- environment.json: software and hardware versions

## Notes
Images are synthetic. Signing uses c2patool's built-in test certificate.
Timings come from one shared Colab VM, so values will vary.
