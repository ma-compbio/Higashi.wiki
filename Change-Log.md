# 2021-3-3
- Feature update
  - Include read_count / kernel density estimation / kernel density estimation local as color scheme for Higashi_vis
  - Include local neighborhood selection function for Higashi_vis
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