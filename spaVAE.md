# src/spaVAE

spaVAE is the dependency-aware deep generative model for spatially resolved transcriptomics (SRT) data.


## [run_spaVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaVAE/run_spaVAE.py)


## [spaVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaVAE/spaVAE.py)

### forward:

Forward pass.

PARAMETERS:<br/>
- **x**: tensor, mini-batch of spatial positions. <br/>
- **y**: tensor, mini-batch of preprocessed counts.<br/>
- **raw_y**: tensor, mini-batch of raw counts.<br/>
- **size_factor**: tensor, mini-batch of size factors.<br/>
- **num_samples**: tensor, number of samplings of the posterior distribution of latent embedding.<br/>
- **raw_y** and **size_factor** are used for NB likelihood.<br/>

RETURNS:<br/>
- Tuple of tensors need for model training.

### batching_latent_samples:

Return latent representation of spots.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **Y**: numpy array, shape (n_spots, n_genes), preprocessed count matrix.. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, low-dimensional representation for each spot.
