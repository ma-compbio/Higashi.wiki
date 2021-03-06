The Higashi-analysis pipeline runs on the imputed contact maps produced by Higashi-main. Please first execute Higashi-main as described [here](Higashi-Usage).

# How Higashi calls single cell A/B compartment scores


# Usage

Please execute the following code:

```bash
cd Code/
python scCompartment.py -c {CONFIG_PATH} -n {NEIGHBOR_FLAG} --calib {CALIB_FLAG} --calib_file {CALIB_FILE}
```

- Fill in the `{CONFIG_PATH}` with the path to the configuration JSON file that you created when executing Higashi-main. 
- Fill in the `{NEIGHBOR_FLAG}` with True or False, which indicates calling TADs on the imputed contact maps with or without utilizing neighboring cells' information.
- Fill in the `{CALIB_FLAG}` with True or False, which indicates whether to calibrate the sign of the compartment scores.
- Fill in the `{CALIB_FILE}` with the path to the calibration file (CG ratio, CpG density or bulk A/B compartment annotations etc.)
