# Initialize the Higashi instance

```python
from higashi.Higashi_wrapper import Higashi
higashi_model = Higashi(config_path)
```

# Data processing 
Run the following commands to process the input data.
```python
higashi.process_data()
```
This function will finish the following tasks:
- generate a dictionary that'll map genomic bin loci to the node id.
- extract data from the data.txt and turn that into the format of hyperedges (triplets)
- create contact maps based on sparse scHi-C for visualization, baseline model, and generate node attributes
- **(Optional)** run linear convolution + random-walk-with-restart (scHiCluster) to impute the contact maps as baseline and visualization
- **(Optional)** process co-assayed signals

The above function is also equivalent to 
```python
higashi.generate_chrom_start_end()
higashi.extract_table()
higashi.create_matrix()
```
Before each step is executed, a message would be printed indicating the progress, which helps the debugging process.

# Train the Higashi model

## Step1: train higashi for getting embeddings
```python
higashi.train_for_embeddings()
```

## Step2: train higashi for contact map imputation without using neighboring information
```python
higashi.train_for_imputation_nbr_0()
higashi.impute_no_nbr()
```

## Step3: train higashi for contact map imputation with neighboring information
```python
higashi.train_for_imputation_with_nbr()
higashi.impute_with_nbr()
```

**Extra Notes: **
Higashi saves parameters of the model and embeddings every 5 epochs, the user can check if the embeddings look good in the process. For instance, the user is not sure how many epochs would Higashi converges on their new dataset and set the `embedding_epoch` as 120 just to be on the safe side. During the training process, the user find that the embeddings converge at around epoch 58. Instead of waiting for 120 epochs to finish, one can just wait till the model finished the 60 epoch (as the model saves parameter every 5 epochs), and interrupt the Higashi program.


