# src/spaVAE

spaMultiVAE is the dependency-aware deep generative model for spatial multi-omics (RNA and ADT) data.

## [run_spaMultiVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaMultiVAE/run_spaMultiVAE.py)

Wrap script to run spaMultiVAE model.

### Parameters:

**--data_file:** data file name.<br/>
**--select_genes:** number of selected genes for analysis, default = 0 means no filtering.  It will use the mean-variance relationship to select informative genes.<br/>
**--select_proteins:** number of selected proteins for analysis, default = 0 means no filtering.  It will use the mean-variance relationship to select informative genes.<br/>
**--batch_size:** mini-batch size, default = "auto", which means if sample size <= 1024 then batch size = 128, if 1024 < sample size <= 2048 then batch size = 256, if sample size > 2048 then batch size = 512.<br/>
**--maxiter:** number of max training iterations, default = 5000.<br/>
**--train_size:** proportion of training set, others will be validating set, default = 0.95.<br/>
**--patience:** patience of early stopping when using validating set, default = 200.<br/>
**--lr:** learning rate, default = 5e-3.<br/>
**--weight_decay:** weight decay coefficient, default = 1e-6.<br/>
**--noise:** coefficient of random Gaussian noise for the encoder, default = 0.<br/>
**--dropoutE:** dropout probability for encoder, default = 0.<br/>
**--dropoutD:** dropout probability for decoder, default = 0.<br/>
**--encoder_layers:** hidden layer sizes of encoder, default = [128, 64].<br/>
**--GP_dim:** dimension of the latent Gaussian process embedding, default = 2.<br/>
**--Normal_dim:** dimension of the latent standard Gaussian embedding, default = 8.<br/>
**--gene_decoder_layers:** hidden layer sizes of gene decoder, default = [128].<br/>
**--protein_decoder_layers:** hidden layer sizes of protein decoder, default = [128].<br/>
**--dynamicVAE:** whether to use dynamicVAE to tune the value of beta, if setting to false, then beta is fixed to initial value.<br/>
**--init_beta:** initial coefficient of the KL loss, default = 10.<br/>
**--min_beta:** minimal coefficient of the KL loss, default = 4.<br/>
**--max_beta:** maximal coefficient of the KL loss, default = 25. min_beta, max_beta, and KL_loss are used for dynamic VAE algorithm.
**--KL_loss:** desired KL_divergence value (GP and standard normal combined), default = 0.025.<br/>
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

## [spaMultiVAE.py](https://github.com/ttgump/spaVAE/blob/main/src/spaMultiVAE/spaMultiVAE.py)

Main model functions of spaMultiVAE.

### forward:

Forward pass.

PARAMETERS:<br/>
- **x**: tensor, mini-batch of spatial locations. <br/>
- **gene_y**: tensor, mini-batch of preprocessed gene counts.<br/>
- **protein_y**: tensor, mini-batch of preprocessed protein counts.<br/>
- **raw_gene_y**: tensor, mini-batch of raw gene counts.<br/>
- **raw_protein_y**: tensor, mini-batch of raw protein counts.<br/>
- **gene_size_factor**: tensor, mini-batch of gene size factors.<br/>
- **num_samples**: tensor, number of samplings of the posterior distribution of latent embedding.<br/>
- **raw_gene_y** and **gene_size_factor** are used for NB likelihood of genes.<br/>
- **raw_protein_y** is used for NB mixture likelihood of proteins.<br/>

RETURNS:<br/>
- Tuple of tensors need for model training.

### batching_latent_samples:

Return latent representation of each spot.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **gene_Y**: numpy array, shape (n_spots, n_genes), preprocessed gene count matrix. <br/>
- **protein_Y**: numpy array, shape (n_spots, n_proteins), preprocessed protein count matrix. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, low-dimensional representation for each spot.

### batching_denoise_counts:

Return denoised counts (decoded) for each spot.

PARAMETERS:<br/>
- **X**: numpy array, shape (n_spots, 2), location information. <br/>
- **gene_Y**: numpy array, shape (n_spots, n_genes), preprocessed gene count matrix. <br/>
- **protein_Y**: numpy array, shape (n_spots, n_proteins), preprocessed protein count matrix. <br/>
- **n_samples**: number of samplings of the posterior distribution of latent embedding. The denoised counts are average of the samplings. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Two numpy arrays of genes and proteins, denoised counts (decoded) for each spot.

### batching_predict_samples:

Return imputed latent representation and denoised counts (decoded) for each testing (unseen) spot.

PARAMETERS:<br/>
- **X_test**: numpy array, shape (n_test_spots, 2), location information of testing spots. <br/>
- **X_train**: numpy array, shape (n_test_spots, 2), location information of training spots. <br/>
- **gene_Y_train**: numpy array, shape (n_spots, n_genes), preprocessed gene count matrix of training spots. <br/>
- **protein_Y_train**: numpy array, shape (n_spots, n_genes), preprocessed protein count matrix of training spots. <br/>
- **n_samples**: number of samplings of the posterior distribution of latent embedding. The denoised counts are average of the samplings. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>

RETURNS:<br/>
- Numpy array, latent representation for each testing spot.
- Numpy array, denoised gene counts (decoded) for each testing spot.
- Numpy array, denoised protein counts (decoded) for each testing spot.

### differential_expression:

Differential expression (DE) analysis method. DE compares group1 vs group2.

PARAMETERS:<br/>
- **group1_idx**: spot index of group 1. <br/>
- **group2_idx**: spot index of group 2. <br/>
- **num_denoise_samples**: default = 10,000, number of samplings in each group. <br/>
- **batch_size**: default = 512, mini-batch size for data loading into mode. <br/>
- **pos**: numpy array, shape (n_spots, 2), location information. <br/>
- **gene_ncounts**: numpy array, shape (n_spots, n_genes), preprocessed gene count matrix. <br/>
- **protein_ncounts**: numpy array, shape (n_spots, n_proteins), preprocessed protein count matrix. <br/>
- **gene_name**: numpy array, shape (n_genes), string array of gene names. <br/>
- **protein_name**: numpy array, shape (n_proteins), string array of protein names. <br/>
- **raw_gene_counts**:  numpy array, shape (n_spots, n_genes), raw gene count matrix. <br/>
- **raw_protein_counts**:  numpy array, shape (n_spots, n_proteins), raw protein count matrix. <br/>
- **estimate_pseudocount**: default = True, whether to estimate pseudocount from data. If not, pseudocount = 0.05 and 0.5 for genes and proteins, respectively. <br/>

RETURNS:<br/>
- Pandas dataframe for genes. Columns are "LFC": estimated group-wise log fold change; "mean_LFC": mean of pairwise log fold change; "median_LFC": median of pairwise log fold change; "sd_LFC": standard deviation of pairwise log fold change; "prob_DE": DE probability; "prob_not_DE": EE probability; "bayes_factor": Bayes factor = log(DE probability/EE probability); "denoised_mean1": average of denoised (decoded) counts of group1; "denoised_mean2": average of denoised (decoded) counts of group2; "raw_mean1": average of raw counts of group1; "raw_mean2": average of raw counts of group2. Row names are gene names. Bayes factor and LFC can be used to prioritize DE genes.
- Pandas dataframe for proteins. Columns are "LFC": estimated group-wise log fold change; "mean_LFC": mean of pairwise log fold change; "median_LFC": median of pairwise log fold change; "sd_LFC": standard deviation of pairwise log fold change; "prob_DE": DE probability; "prob_not_DE": EE probability; "bayes_factor": Bayes factor = log(DE probability/EE probability); "denoised_mean1": average of denoised (decoded) counts of group1; "denoised_mean2": average of denoised (decoded) counts of group2; "raw_mean1": average of raw counts of group1; "raw_mean2": average of raw counts of group2. Row names are protein names. Bayes factor and LFC can be used to prioritize DE proteins.

### train_model:

Model training function.

PARAMETERS:<br/>
- **pos**: numpy array, shape (n_spots, 2), location information. <br/>
- **gene_ncounts**: numpy array, shape (n_spots, n_genes), preprocessed gene count matrix. <br/>
- **gene_raw_counts**: numpy array, shape (n_spots, n_genes), raw gene count matrix. <br/>
- **gene_size_factor**: numpy array, shape (n_spots), the gene size factor of each spot, which is need for the NB loss. <br/>
- **protein_ncounts**: numpy array, shape (n_spots, n_proteins), preprocessed protein count matrix. <br/>
- **protein_raw_counts**: numpy array, shape (n_spots, n_proteins), raw protein count matrix. <br/>
- **lr**: default = 0.001, learning rate for AdamW optimizer. <br/>
- **weight_decay**: default = 1e-6, weight decay for AdamW optimizer. <br/>
- **maxiter**: default = 5000, maximum number of iterations. <br/>
- **patience**: default = 200, Patience for early stopping. <br/>
- **save_model**: default = True, whether to save the model weights. <br/>
- **model_weights**: default = "model.pt", file name to save the model weights. <br/>
- **print_kernel_scale**: default = True, whether to print current kernel scale during training steps. <br/>

## [SVGP.py](https://github.com/ttgump/spaVAE/blob/main/src/spaMultiVAE/SVGP.py)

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

Compute variational loss of Gaussian process ($L_H$ in the equation (4)) for the current mini-batch data.

PARAMETERS:<br/>
- **x**: tensor, shape (batch, 2), auxiliary (location) information for current batch. <br/>
- **y**: tensor, shape (batch, 1), latent mean vector for current dimension, output by the encoder network. <br/>
- **noise**: tensor, shape (batch, 1), latent variance vector for current dimension, output by the encoder network. <br/>
- **mu_hat**: tensor, posterior mean for current dimension (equation (5)). <br/>
- **A_hat**: tensor, (diagonal of) posterior covariance matrix for current dimension (equation (5)). <br/>

RETURN:<br/>
- sum_term, KL_term (variational loss = sum term + KL term)

### approximate_posterior_params:

Compute posterior parameters for the current mini-batch data ($\boldsymbol{\mu}_b^l$ and $\boldsymbol{A}_b^l$ in equation (5))

PARAMETERS:<br/>
- **index_points_test**: tensor, testing set of auxiliary (location) information. <br/>
- **index_points_train**: tensor, training set of auxiliary (location) information. <br/>
- **y**: tensor, shape (batch, 1), latent mean vector for current dimension, output by the encoder network. <br/>
- **noise**: tensor, shape (batch, 1), latent variance vector for current dimension, output by the encoder network. <br/>

RETURN:<br/>
- mean_vector, B: $\boldsymbol{m}_b^l$ and $\boldsymbol{B}_b^l$ in equation (7). <br/>
- mu_hat, A_hat: $\boldsymbol{\mu}_b^l$ and $\boldsymbol{A}_b^l$ in equation (5). <br/>

## [kernel.py](https://github.com/ttgump/spaVAE/blob/main/src/spaMultiVAE/kernel.py)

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
