# src/spaVAE

spaVAE is the dependency-aware deep generative model for spatially resolved transcriptomics (SRT) data.

## [run_spaVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaVAE/run_spaVAE.py)

Wrap script to run spaVAE model.

### Parameters:

**--data_file:** data file name.<br/>
**--select_genes:** number of selected genes for embedding analysis, default = 0 means no filtering.  It will use the mean-variance relationship to select informative genes.<br/>
**--batch_size:** mini-batch size, default = 512.<br/>
**--maxiter:** number of max training iterations, default = 2000.<br/>
**--lr:** learning rate, default = 1e-3.<br/>
**--weight_decay:** weight decay coefficient, default = 1e-2.<br/>
**--noise:** coefficient of random Gaussian noise for the encoder, default = 0.<br/>
**--dropoutE:** dropout probability for encoder, default = 0.<br/>
**--dropoutD:** dropout probability for decoder, default = 0.<br/>
**--encoder_layers:** hidden layer sizes of encoder, default = [128, 64, 32].<br/>
**--z_dim:** size of bottleneck layer, default = 2 for spaVAE and spaMultiVAE, and default = 5 for spaPeakVAE.<br/>
**--decoder_layers:** hidden layer sizes of decoder, default = [32].<br/>
**--beta:** coefficient of the reconstruction loss, default = 20.<br/>
**--num_samples:** number of samplings of the posterior distribution of latent embedding during training, default = 1.<br/>
**--fix_inducing_points:** fixed or trainable inducing points, default = True, which means inducing points are fixed.<br/>
**--grid_inducing_points:** whether to use 2D grid inducing points or k-means centroids of positions as inducing points, default = True. "True" for 2D grid, "False" for k-means centroids.<br/>
**--inducing_point_steps:** if using 2D grid inducing points, set the number of 2D grid steps, default = None. Needed when grid_inducing_points = True.<br/>
**--inducing_point_nums:** if using k-means centroids on positions, set the number of inducing points, default = None. Needed when grid_inducing_points = False.<br/>
**--fixed_gp_params:** kernel scale is fixed or not, default = False, which means kernel scale is trainable.<br/>
**--loc_range:** positional locations will be scaled to the specified range. For example, loc_range = 20 means x and y locations will be scaled to the range 0 to 20, default = 20.<br/>
**--kernel_scale:** initial kernel scale, default = 20.<br/>
**--model_file:** file name to save weights of the model, default = model.pt<br/>
**--final_latent_file:** file name to output final latent representations, default = final_latent.txt.<br/>
**--denoised_counts_file:** file name to output denoised counts, default = denoised_mean.txt.<br/>
**--device:** pytorch device, default = cuda.<br/>

The most critical parameter is **inducing_point_steps** or **inducing_point_nums**, which controls the number of inducing points in the Gaussian process prior. Less number of inducing points would have higher computational efficiency, but more number could capture more complex spatial patterns. If using **inducing_point_steps**, then n_inducing_points = $(\text{inducing\\_point\\_steps}+1)^2$.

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

Return latent representation of each spot.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **Y**: numpy array, shape (n_spots, n_genes), preprocessed count matrix. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, low-dimensional representation for each spot.

### batching_denoise_counts:

Return denoised counts (decoded) for each spot.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **Y**: numpy array, shape (n_spots, n_genes), preprocessed count matrix. <br/>
- **n_samples**: number of samplings of the posterior distribution of latent embedding. The denoised counts are average of the samplings. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, denoised counts (decoded) for each spot.

### batching_predict_samples:

Return imputed latent representation and denoised counts (decoded) for each testing (unseen) spot.

PARAMETERS:<br/>
- **X_test**: numpy array, shape (n_test_spots, 2), location information of testing spots. <br/>
- **X_train**: numpy array, shape (n_test_spots, 2), location information of training spots. <br/>
- **Y_train**: numpy array, shape (n_spots, n_genes), preprocessed count matrix of training spots. <br/>
- **n_samples**: number of samplings of the posterior distribution of latent embedding. The denoised counts are average of the samplings. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, latent representation for each testing spot.
- Numpy array, denoised counts (decoded) for each testing spot.

### differential_expression:

Differential expression (DE) analysis method. DE compares group1 vs group2.

PARAMETERS:<br/>
- **group1_idx**: spot index of group 1. <br/>
- **group2_idx**: spot index of group 2. <br/>
- **num_denoise_samples**: default = 10,000, number of samplings in each group. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>
- **pos**: numpy array, shape (n_spots, 2), location information. <br/>
- **ncounts**: numpy array, shape (n_spots, n_genes), preprocessed count matrix. <br/>
- **gene_name**: numpy array, shape (n_genes), string array of gene names. <br/>
- **raw_counts**:  numpy array, shape (n_spots, n_genes), raw count matrix. <br/>
- **n_samples**: number of samplings of the posterior distribution of latent embedding. The denoised counts are average of the samplings. <br/>
- **estimate_pseudocount**: default = True, whether to estimate pseudocount from data. If not, pseudocount = 0.01 <br/>

RETURNS:<br/>
- Pandas dataframe. Columns are "LFC": estimated log fold change; "denoised_mean1": average of denoised (decoded) counts of group1; "denoised_mean2": average of denoised (decoded) counts of group2; "raw_mean1": average of raw counts of group1; "raw_mean2": average of raw counts of group2. Row names are gene names. LFC can be used to prioritize DE genes.

### train_model:

Model training function.

PARAMETERS:<br/>
- **pos**: numpy array, shape (n_spots, 2), location information. <br/>
- **ncounts**: numpy array, shape (n_spots, n_genes), preprocessed count matrix. <br/>
- **raw_counts**: numpy array, shape (n_spots, n_genes), raw count matrix. <br/>
- **size_factor**: numpy array, shape (n_spots), the size factor of each spot, which is need for the NB loss. <br/>
- **lr**: default = 0.001, learning rate for AdamW optimizer. <br/>
- **weight_decay**: default = 0.001, weight decay for AdamW optimizer. <br/>
- **maxiter**: default = 2000, maximum number of iterations. <br/>
- **save_model**: default = True, whether to save the model weights. <br/>
- **model_weights**: default = "model.pt", file name to save the model weights. <br/>
- **print_kernel_scale**: default = True, whether to print current kernel scale during training steps. <br/>