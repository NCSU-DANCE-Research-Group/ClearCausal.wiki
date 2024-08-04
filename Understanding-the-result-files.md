# Understanding the result files

The script generates result folders for each bug, prefixed with `res_avg_std`. By default, the `combined_correlation_results_wdependency` file contains the ClearCausal results. Each folder contains:

- `combined_correlation_results_wdependency` - Results with dependency filtering.
- `combined_correlation_results_wnamespace` - Results with namespace filtering.
- `combined_correlation_results_pure` - Results without filtering.

Files with 'all' in the name include results for each experiment repetition.