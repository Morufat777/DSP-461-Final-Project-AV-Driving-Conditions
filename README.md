# DSP-461-Final-Project-AV-Driving-Conditions
Which weather, lighting, and road conditions are associated with accident severity(traffic Impact)? Multiclass classification on US Accidents data
## Files
- `Project File.ipynb`: full analysis (sampling, cleaning, models, feature importance)
- `accidents_300k_v2.parquet`: the exact random sample (300,000 rows, seed 42) used in the results

## How to run
1. Open the notebook in Google Colab and upload `accidents_300k_v2.parquet` next to it.
2. Run all cells. If the parquet is missing, the notebook re-downloads the full dataset
   (`nateraw/us-accidents` on Hugging Face) and redraws a sample, which may differ slightly.

## Notes
Severity measures traffic impact (delay). Results are associations, not causes.
