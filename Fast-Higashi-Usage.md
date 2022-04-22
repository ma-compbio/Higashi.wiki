# Data processing 

## Higashi processing (input data to sparse contact maps)
Fast-Higashi shares the same set of input as Higashi, and thus uses the same code to parse them. 

Run the following commands to process the input data (only needs to be run once). 
```python
from higashi.Higashi_wrapper import Higashi
higashi_model = Higashi(config_path)
higashi_model.process_data()
```
This function will finish the following tasks:
- generate a dictionary that'll map genomic bin loci to the node id.
- extract data from the data.txt and turn that into the format of hyperedges (triplets)
- create contact maps based on sparse scHi-C for visualization, baseline model, and generate node attributes
- **(Optional)** run linear convolution + random-walk-with-restart (scHiCluster) to impute the contact maps as baseline and visualization
- **(Optional)** process co-assayed signals

The above function is also equivalent to 
```python
higashi_model.generate_chrom_start_end()
higashi_model.extract_table()
higashi_model.create_matrix()
```
Before each step is executed, a message would be printed indicating the progress, which helps the debugging process.

## Fast-Higashi only processing (sparse contact maps to sparse tensors)

```python
from fasthigashi.FastHigashi_Wrapper import *
# Initialize the model
model = FastHigashi(config_path=config_path,
	             path2input_cache="/work/magroup/ruochiz/fast_higashi_git/pfc_500k",
	             path2result_dir="/work/magroup/ruochiz/fast_higashi_git/pfc_500k",
	             off_diag=100,
	             filter=False,
	             do_conv=False,
	             do_rwr=False,
	             do_col=False,
	             no_col=False)
# Pack from sparse mtx to tensors
model.prep_dataset()
```
Meaning of the parameters:




# Run the model

```python
model.run_model(dim1=.6,
                rank=256,
                n_iter_parafac=1,
                extra="")
```

# Get the results

```python
embedding = model.fetch_cell_embedding(final_dim=256)
```

