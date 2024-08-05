# Understanding the result files

### Root cause service inference
The script generates result folders for each bug, prefixed with `res_avg_std`. By default, the `combined_correlation_results_wdependency` file contains the ClearCausal results. Recall that ClearCausal considers candidates from the service dependency graph during its root cause inference. 
Each folder contains:  

- `combined_correlation_results_wdependency` - Results with dependency filtering. 
- `combined_correlation_results_wnamespace` - Results with namespace filtering.
- `combined_correlation_results_pure` - Results without filtering.

Files with 'all' in the name include results breakdown for each experiment repetition.

### Root cause function indentification
For the function identification analysis, `combined_correlation_results_pure` contains the ClearCausal results while the corresponding file with 'all' suffix contains the results breakdown.  
Recall, that the service has been narrowed down so this stage does not involve service dependency filtering.  