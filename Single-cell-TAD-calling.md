The Higashi-analysis pipeline runs on the imputed contact maps produced by Higashi-main. Please first execute Higashi-main as described [here](Higashi-Usage).

# How Higashi calls single cell TAD-like domain boundaries
## Step 1: Calculating single cell insulation score
Higashi calls TAD-like boundaries using the insulation score based method (Crane et al., *Nature*, 2015)
We denote the contact map as *M* and the window size as *w*.
The insulation score *s* at position *x* is calculated as:

<img src="https://github.com/ma-compbio/Higashi/blob/main/figs/eq1.png" align="middle"
     alt="logo" width="400">

# Usage

Please execute the following code:

```bash
cd Code/
python scTAD.py -c {CONFIG_PATH} -n {NEIGHBOR_FLAG} --window_ins {WINDOW1} --window_tad {WINDOW2}
```

Fill in the `{CONFIG_PATH}` with the path to the configuration JSON file that you created when executing Higashi-main. 
Fill in the `{NEIGHBOR_FG}` with True or False which indicates calling TADs on the imputed contact maps with or without utilizing neighboring cells' information.
Fill in the `{WINDOW1}` with int, which represents the window size to calculate the insulation scores.
Fill in the `{WINDOW2}` with int, which represents the window size to call the boundaries based on the insulation scores (the local minima of the insulation scores within the windows would be a potential domain boundary).



