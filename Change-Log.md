# 2021-03-20
- Feature update
  - Much faster imputation with pytorch sparse operations
  - Add options for imputing batch-effects corrected contact maps
- Bug fix
  - Fix the parser for scA/B compartment calling
  - Fix the imputation process (previous version accidentally include batch effects related factors again)

# 2021-03-13
- Feature update
  - Runtime and memory optimization for processing structured dataframe (with multiprocessing support).
  - Add options for not imputing
  - Add options for customizable epoch numbers and automatically loading previous models
- Bug fix
  - Previous version has an error that when the `data.txt` include a chromosome that is not included in the chrom_list, the interactions of that chromosome would be randomly included.
  - Previous version used wrong version of code for batch effects removal.
  - Accidentally include batch effects related factors in the imputation scheme.
 
# 2021-03-05
- Feature update
  - Post processing of the Higashi-main results
    - Merge hdf5 results from multiple process
    - **Match the distribution of contact map values between the output and the populational Hi-C**
  - Higashi-vis update
    - Include read_count / kernel density estimation / kernel density estimation local as color scheme for Higashi-vis
    - Include local neighborhood selection function for Higashi-vis
    - Include more colormap options for Higashi-vis
    - Include compartment calling options for Higashi-vis
  - Higashi-analysis update
    - Include A/B sign calibration function and the corresponding script


- Bug fix
   - Fix the calculation of weights of the neighborhood information

# 2021-Feb
- Feature update
  - Adding single cell TAD calling code
  - Adding single cell compartment calling code
  - We now use fbpca to handle PCA of extremely large feature matrices
  - **Beta version of removing batch effects of scHi-C (by including batch_id as part of the input)**
  - **Memory usage optimization (The memory usage is now 20% of the previous version on the sn-m3c-seq dataset)**
  - Remove the optional smoothing and quantile normalization options due to computational efficiency
  - Allow customizable UMAP/TSNE parameters for Higashi-vis
  - Include linear-conv+rwr imputation results for visualization