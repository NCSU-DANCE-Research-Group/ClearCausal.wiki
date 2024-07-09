# Change to a different analysis mode
The code artifact can be adjusted to run and compare different analysis modes

## Change to root cause service / function analysis mode
`ROOT_CAUSE_FUNCTION_ANALYSIS` in the `settings.py` file:  

`True`: root cause function analysis.  
`False`: root cause service analysis.

## Change to FCA mode (default) / MI + Anomaly detection (but no Alignment) / the pure mode (no Anomaly detection or Alignment)
`ANOMALY_DETECTION_MODEL` and `ALIGN_ANOMALY` in the `calculate_correlation.py` file

|         | ANOMALY_DETECTION_MODEL | ALIGN_ANOMALY |
|---------|-------------------------|---------------|
| FCA (default)    | "som"            | True          |
| MI + AD (but no Alignment) | "som"            | False         |
| Pure (no Anomaly detection or Alignment)    | None                    | False         |