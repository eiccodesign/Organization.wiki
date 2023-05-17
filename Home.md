
***
# Welcome to the Organization wiki!
# Deep Sets Training (UCR GPU local cluster)
1. Modify the `configs/default.yml` ,number of files you want to open `num_procs`, `batch size=2048` 
2. Reducing the parameter `num_procs` to 2 allowed me to run the training over 100 epochs with memory issue
1. Modify number of files in training and validation accordingly 
3. If you are running the training for the first time then you should turn following parameters in `configs/default.yml` file as below
  * `already_preprocessed: False`
*   `calc_stats: True` 
* make directory `preprocessed_data`
4. Once you change it Run `train_block.py` . This saves mean and std and saves process data
5. Once data is saved you can switch back the above parameters to orginal state and run 
7. At UCR, files are at: `/media/miguel/Elements/Data_hcali/Data1/log10_Uniform_03-23/`

# Running training with HCAL and ECAL data:
1. Data are at UCR cluster `'/media/miguel/Elements/Data_hcali/Data1/log10_Uniform_03-23/log10_pi+_100_10k_17deg_ECAL_1/'
2. Change configs/default.yaml
* change 'data_dir' to reflect the proper path for the ECAL + HCAL data 
* Change num_features: 4, to total input you want to provide , Here E, X ,Y, Z (4 inputs) 
* output_dim: 1, change accordingly for energy only regression (set to 1) energy + theta (set to 2)
3. Change in train_block.py
* If you want HCAL only data regression pick => from g`enerators` import MPGraphDataGenerator 
* If you want HCAL + ECAL data regression pick => from `generators_ecal` import MPGraphDataGenerator 
4. Analyze the predicttion using the notebook `Ecal_hcal_plot_prediction`

# Running Standalone Inference
inference.py loads the a model in the results directory, specified by `--results_dir`.
The standard running script, train_block.py runs inference as the last step, but this is useful for re-running inference by itself, or changing the inference files. Currently, it reads the config file used by the model you are trying to run inference with, but one can add a `--test_dir` flag in the future, to have the model predict on an entirely new dataset, not part of the original train/val/test split.

to run, simply do:

_*python inference.py --resultsdir [directory containing model .index and .data files]*_

The inference script also supports a separate `test_dir` file. The model is still loaded from `results_dir`, but the input test files can be specified with this flag, along with the number of test files, `--num_test_files`.
If the number of test files is not specified, it's grabbed from the config in the results dir. To run inference with a specific test directory:

_*python inference.py --resultsdir [directory containing model .index and .data files] --test_dir [directory containing .root files] --num_test_files [N] *_