# API documents

## src/spaVAE

### spaVAE.py

#### [forward](https://github.com/ttgump/spaVAE/blob/ddabb8145abe1ec14e7176f02fca44c94f0d95e4/src/spaVAE/spaVAE.py#LL56C9-L56C16):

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

#### [batching_latent_samples](https://github.com/ttgump/spaVAE/blob/ddabb8145abe1ec14e7176f02fca44c94f0d95e4/src/spaVAE/spaVAE.py#LL152C9-L152C32):

Return latent representation of spots.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **Y**: numpy array, shape (n_spots, n_genes), preprocessed count matrix.. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, low-dimensional representation for each spot.

