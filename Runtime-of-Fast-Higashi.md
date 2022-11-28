Unless stated, all numbers reported at running Fast-Higashi at 500kb resolution on all autosomal chromosomes.
All numbers are consistent with the uploaded tutorial notebook. 

## Runtime for processing

| Dataset | Number of cells |  Runtime - contact pairs 2 sparse matrix | Runtime - sparse matrix to sparse tensor | 
| - | - | - | - |
| Tan et al. Cell 2021 (mousebrain) | 1954 | 71.38s | 24.65s | 
| Tan et al. Cell 2021 (mousebrain + visual cortex) | 3646 | 120.39s | 42.54s |
| Lee et al. Nature Methods 2019 (human PFC) | 4238 | 100.43s | 70.39s | 
| Liu et al. Nature 2021 (mouse hippocampus) | 5398 | 85.82s | 62.14s | 
| Heffel et al. biorxiv 2022 (human developing brain) | 53063 | 955.21s | 841.25s | 
| Kim et al. Plos Compbio 2020 (subset) | 6388 | 26.48s | 40.79s | 
| Kim et al. Plos Compbio 2020 (all) | 
| Ramani et al. Nature Methods 2017 (ML1 + ML3 - 1mb) | 620 | 5.11s | 5.79s | 
| Ramani et al. Nature Methods 2017 (all - 1mb) | 2271 | 20.65s | 17.55 s | 


## Runtime for tensor decomposition
main factor that decides are hyperparameters:
1. do linear convolution or partial random walk with restart or not
2. tolerance. (Suggested 3e-4 for high-cov data with medium number of cells, 2e-5 for low-cov data or data with large number of cells. Overall, one should try to run with 3e-4 first, inspect the results, and fine tune the model with 2e-5 or even smaller threshold when needed. Fast-Higashi will resume previous training. )

| Dataset | Number of cells| Hyperparam: Tol |Hyperparam: conv / rwr | Runtime - tensor decomposition | 
| - | - | - | - | - |
| Tan et al. Cell 2021 (mousebrain) | 1954 | 3e-4 | F/F | 231.01s | 
| Tan et al. Cell 2021 (mousebrain) | 1954 | 2e-5 | F/F | 980.94s | 
| Tan et al. Cell 2021 (mousebrain) | 1954 | 3e-4 | F/T | 239.49s | 
| Tan et al. Cell 2021 (mousebrain + visual cortex) | 3646 | 3e-4 | F/T | 236.23s | 
| Lee et al. Nature Methods 2019 (human PFC) | 1954 | 3e-4 | F/F | 327.46s | 
| Liu et al. Nature 2021 (mouse hippocampus) | 5398 | 2e-5 | F/T | 824.19s | 
| Heffel et al. biorxiv 2022 (human developing brain) | 53063 | 2e-5 | F/F | 1682.03s | 
| Kim et al. Plos Compbio 2020 (subset) | 6388 | 2e-5 | T/T | 
| Ramani et al. Nature Methods 2017 (ML1 + ML3 - 1mb) | 620 |2e-5 | T/T | 147.36s | 
| Ramani et al. Nature Methods 2017 (all - 1mb) | 2271 | 2e-5 | T/T | 409.38s | 
