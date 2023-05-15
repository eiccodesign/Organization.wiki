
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


## Information about the simulation data
* Files are stored at Borax Cluster : `/usr/workspace/hip/eic/`
* There are 2 directories each for log2 and log10  generated files
* Directory `log10_Uniform_03-23`, Files are generated in log10 space
* Directory `log2_Uniform_Feb7`, Files are generated in log2 space

#### Log 10 Files are at Borax: `/usr/workspace/hip/eic/log10_Uniform_03-23`
* Description of different directories is in table below. 
* For same configuration to have sufficient data files are produced in several batches. Files with extension as "_1", "_2" so on are in same configuration but from different batches of production

### HCAL FILES PARTICLE FALLS IN THE HCAL
* HCAL INSERT  + HCAL ARE IN SIMULATION
<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Events</th>
    <th>Energy</th>
    <th></th>
  </tr>
  <tr>
    <td>log10_pi+_discrete_17deg_100_6k_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
    <td>Discrete Energy </td>
  </tr>
  <tr>
    <td>log10_pi+_discrete_17deg_100_6k_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
   <td>Discrete Energy</td>
  </tr>
<tr>
    <td>log10_pi+_discrete_17deg_100_6k_3</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
   <td>Discrete Energy</td>
  </tr>
<tr>
    <td>log10_pi+_discrete_17deg_20_20k</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 20 files each 20k events</td>
    <td>Discrete Energy </td>
  </tr>
<tr class="blank_row">
    <td colspan="5"></td>
</tr>
<td style="background-color: grey;"></td>
<tr>
    <td>log10_pi+_Uniform_0-140 GeV_17deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_Uniform_0-140GeV_17deg_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_Uniform_0-140GeV_17deg_3</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_3</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_4</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_discrete_17deg_1</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
   <td>Discrete Energy</td>
  </tr>
<tr>
    <td>log10_e-_discrete_17deg_2</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
   <td>Discrete Energy</td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>10 -30 deg</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
  </tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>10 - 30 deg</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
  </tr>


<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_Uniform_0-95_17deg_1</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
  </tr>

<tr>
    <td>log10_e-_Uniform_0-95_17deg_2</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
  </tr>
</table>

### Data for HCAL INSERT (particle falls in HCAL INSERT ACCEPTANCE (DETECTOR IN SIMULATION HCAL and HCAL INSERT) 
* Log 10 Files which can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23
<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Events</th>
    <th>Energy</th>
    <th></th>
  </tr>
  <tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_2</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_3</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_uniform_2.83deg_100_10k_1</td>
    <td>e<sup>-</sup></td>
    <td>2.83 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr>
    <td>log10_e-_uniform_2.83deg_100_10k_2</td>
    <td>e<sup>-</sup></td>
    <td>2.83 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>
</table>
### Data for HCAL INSERT  +  ECAL + HCAL
* Log 10 Files which can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23

<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Events</th>
    <th>Energy</th>
    <th></th>
  </tr>

<tr>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr>
    <td>log10_pi+_100_10k_17deg_ECAL_2</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_ECAL_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>

<tr>
    <td>log10_pi+_100_10k_10-30deg_ECAL_2</td>
    <td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
  </tr>


   

