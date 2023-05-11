# src/spaVAE

spaLDVAE is spaVAE with linear decoder, which can be used for detecting spatially variable genes or peaks.

## [run_spaLDVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/run_spaLDVAE.py)

Wrap script to run spaLDVAE model for SRT data.

### Parameters:

**--data_file:** data file name.<br/>
**--select_genes:** number of selected genes for analysis, default = 0 means no filtering.  It will use the mean-variance relationship to select informative genes.<br/>
**--batch_size:** mini-batch size, default = 512.<br/>
**--maxiter:** number of max training iterations, default = 2000.<br/>
**--lr:** learning rate, default = 1e-3.<br/>
**--weight_decay:** weight decay coefficient, default = 1e-2.<br/>
**--noise:** coefficient of random Gaussian noise for the encoder, default = 0.<br/>
**--dropoutE:** dropout probability for encoder, default = 0.<br/>
**--dropoutD:** dropout probability for decoder, default = 0.<br/>
**--encoder_layers:** hidden layer sizes of encoder, default = [128, 64, 32].<br/>
**--z_dim:** size of bottleneck layer, default = 5.<br/>
**--beta:** coefficient of the reconstruction loss, default = 1.<br/>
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

## [run_spaPeakLDVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/run_spaPeakLDVAE.py)

Wrap script to run spaLDVAE model for spatial ATAC-seq data.

### Parameters:

**--data_file:** data file name.<br/>
**--select_genes:** number of selected genes for analysis, default = 0 means no filtering.  It will use the mean-variance relationship to select informative genes.<br/>
**--batch_size:** mini-batch size, default = 512.<br/>
**--maxiter:** number of max training iterations, default = 2000.<br/>
**--lr:** learning rate, default = 1e-3.<br/>
**--weight_decay:** weight decay coefficient, default = 1e-2.<br/>
**--noise:** coefficient of random Gaussian noise for the encoder, default = 0.<br/>
**--dropoutE:** dropout probability for encoder, default = 0.<br/>
**--dropoutD:** dropout probability for decoder, default = 0.<br/>
**--encoder_layers:** hidden layer sizes of encoder, default = [[512, 256, 128].<br/>
**--z_dim:** size of bottleneck layer, default = 5.<br/>
**--beta:** coefficient of the reconstruction loss, default = 1.<br/>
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

## [spaLDVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/spaLDVAE.py)

spaLDVAE model for SRT data.

### forward:

Forward pass.

PARAMETERS:<br/>
- **x**: tensor, mini-batch of spatial locations. <br/>
- **y**: tensor, mini-batch of preprocessed counts.<br/>
- **raw_y**: tensor, mini-batch of raw counts.<br/>
- **size_factor**: tensor, mini-batch of size factors.<br/>
- **num_samples**: tensor, number of samplings of the posterior distribution of latent embedding.<br/>
- **raw_y** and **size_factor** are used for NB likelihood.<br/>

RETURNS:<br/>
- Tuple of tensors need for model training.

### spatial_score:

Return spatial score for each gene, which is quantified by the reconstruction importance of the GP embedding part.

PARAMETERS:<br/>
- **gene_name**: numpy array, shape (n_spots, 2), location information. <br/>

RETURNS:<br/>
- Pandas dataframe. Columns are "spatial_score": reconstruction importance of the GP embedding part, "non_spatial_score": reconstruction importance of the standard Gaussian embedding part.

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

## [spaPeakLDVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/spaPeakLDVAE.py)

spaLDVAE model for spatial ATAC-seq data.

### forward:

Forward pass.

PARAMETERS:<br/>
- **x**: tensor, mini-batch of spatial locations. <br/>
- **y**: tensor, mini-batch of preprocessed (binarized) counts.<br/>
- **num_samples**: tensor, number of samplings of the posterior distribution of latent embedding.<br/>

RETURNS:<br/>
- Tuple of tensors need for model training.

### spatial_score:

Return spatial score for each gene, which is quantified by the reconstruction importance of the GP embedding part.

PARAMETERS:<br/>
- **peak_name**: numpy array, shape (n_spots, 2), location information. <br/>

RETURNS:<br/>
- Pandas dataframe. Columns are "spatial_score": reconstruction importance of the GP embedding part, "non_spatial_score": reconstruction importance of the standard Gaussian embedding part.

### train_model:

Model training function.

PARAMETERS:<br/>
- **pos**: numpy array, shape (n_spots, 2), location information. <br/>
- **ncounts**: numpy array, shape (n_spots, n_peaks), preprocessed count matrix. <br/>
- **lr**: default = 0.001, learning rate for AdamW optimizer. <br/>
- **weight_decay**: default = 0.001, weight decay for AdamW optimizer. <br/>
- **maxiter**: default = 2000, maximum number of iterations. <br/>
- **save_model**: default = True, whether to save the model weights. <br/>
- **model_weights**: default = "model.pt", file name to save the model weights. <br/>
- **print_kernel_scale**: default = True, whether to print current kernel scale during training steps. <br/>

## [SVGP.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/SVGP.py)

Sparse variational Gaussian process.

### kernel_matrix:

Computes GP kernel matrix $K(x, y)$.

PARAMETERS:<br/>
- **x**: tensor, position vector x. <br/>
- **y**: tensor, position vector y. <br/>
- **diag_only**: whether or not to only compute diagonal terms of the kernel matrix. <br/>

RETURN:<br/>
- kernel matrix

### variational_loss:

Compute variational loss of Gaussian process ($L_H$ in the equation (2)) for the current mini-batch data.

PARAMETERS:<br/>
- **x**: tensor, shape (batch, 2), auxiliary (location) information for current batch. <br/>
- **y**: tensor, shape (batch, 1), latent mean vector for current dimension, output by the encoder network. <br/>
- **noise**: tensor, shape (batch, 1), latent variance vector for current dimension, output by the encoder network. <br/>
- **mu_hat**: tensor, posterior mean for current dimension (equation (3)). <br/>
- **A_hat**: tensor, (diagonal of) posterior covariance matrix for current dimension (equation (3)). <br/>

RETURN:<br/>
- sum_term, KL_term (variational loss = sum term + KL term)

### approximate_posterior_params:

Compute posterior parameters for the current mini-batch data ($\boldsymbol{\mu}_b^l$ and $\boldsymbol{A}_b^l$ in equation (3))

PARAMETERS:<br/>
- **index_points_test**: tensor, testing set of auxiliary (location) information. <br/>
- **index_points_train**: tensor, training set of auxiliary (location) information. <br/>
- **y**: tensor, shape (batch, 1), latent mean vector for current dimension, output by the encoder network. <br/>
- **noise**: tensor, shape (batch, 1), latent variance vector for current dimension, output by the encoder network. <br/>

RETURN:<br/>
- mean_vector, B: $\boldsymbol{m}_b^l$ and $\boldsymbol{B}_b^l$ in equation (6). <br/>
- mu_hat, A_hat: $\boldsymbol{\mu}_b^l$ and $\boldsymbol{A}_b^l$ in equation (3). <br/>

## [kernel.py](https://github.com/ttgump/spaVAE/blob/main/src/spaLDVAE/kernel.py)

Kernel functions.

### CauchyKernel:

Cauchy kernel.

- **forward**: calculate $K(x,y)$. x, y are auxiliary (location) information. <br/>
- **forward_diag**: calculate diagonal elements of $K(x,y)$. x, y are auxiliary (location) information. <br/>

### BatchedCauchyKernel:

Batched version of Cauchy kernel (integrating different batches).

- **forward**: calculate $x_{batch}y_{batch}K(x,y)$. x, y are auxiliary (location) information, and sample_x, sample_y are one-hot encoded batch index. <br/>
- **forward_diag**: calculate diagonal elements of x, y are auxiliary (location) information, and sample_x, sample_y are one-hot encoded batch index. <br/>

### EQKernel:

Exponentiated quadratic kernel.

- **forward**: calculate $K(x,y)$. x, y are auxiliary (location) information. <br/>
- **forward_diag**: calculate diagonal elements of $K(x,y)$. x, y are auxiliary (location) information. <br/>

### BatchedEQKernel:

Batched version of exponentiated quadratic kernel (integrating different batches).

- **forward**: calculate $x_{batch}y_{batch}K(x,y)$. x, y are auxiliary (location) information, and sample_x, sample_y are one-hot encoded batch index. <br/>
- **forward_diag**: calculate diagonal elements of $x_{batch}y_{batch}K(x,y)$. x, y are auxiliary (location) information, and sample_x, sample_y are one-hot encoded batch index. <br/>
