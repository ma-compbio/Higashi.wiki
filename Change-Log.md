# 2021-3-5
- Feature update
  - Post processing of the Higashi-main results
    - Merge hdf5 results from multiple process
    - Match the distribution of contact map values between the output and the populational Hi-C
  - Include more colormap options for Higashi-vis
  - Include compartment calling options for Higashi-vis

# 2021-3-3
- Feature update
  - Include read_count / kernel density estimation / kernel density estimation local as color scheme for Higashi-vis
  - Include local neighborhood selection function for Higashi-vis
- Bug fix
 - Fix the calculation of weights of the neighborhood information
# 2021-2-22 
- Feature update
  - Adding single cell TAD calling code
  - Adding single cell compartment calling code


# 2021-2-14
- Feature update
  - We now use fbpca to handle PCA of extremely large feature matrices
  - Beta version of removing batch effects of scHi-C (by including batch_id as part of the input)
  - Memory usage optimization (The memory usage is now 20% of the previous version on the sn-m3c-seq dataset)
  - Remove the optional smoothing and quantile normalization options due to computational efficiency
  - Allow customizable UMAP/TSNE parameters for Higashi-vis
  - Include linear-conv+rwr imputation results for visualization