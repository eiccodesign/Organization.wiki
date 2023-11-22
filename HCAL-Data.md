## HCAL SETUP FOR THE SIMULATION
1. ATHENA model `hcal_forward_ATHENA.xml` was adopted. Copy of configuration file used can be found [here](https://github.com/bk806714/generate_data/tree/main/eic/hadron_endcap_copy).
2. Single layer thickness (2.34 cm) = Absorber (Steel235) thickness (2.0 cm) + Scintillator thickness (0.3 cm) +  Air thickness (0.04) 
  Steel235 = Fe (99.8%) + C (0.2%), density = 7.85 g/<text>cm&sup3;</text> 
3. Length of hcal = 130.7 cm,
   55 x 2.34 + 2.0 cm (last layer of steel absorber)
4. X, Y cell size = 10 x 10 <text>cm&sup2;</text>
5. Z-min position = 380 cm 
6. Z-max position= 380 + 2.54 x 55 = 508.7 cm



## Information about the simulation data
* Files are stored at Borax Cluster : `/usr/workspace/hip/eic/`
* There are 2 directories each for log2 and log10  generated files
* Directory `log10_Uniform_03-23`, Files are generated in log10 space
* Directory `log2_Uniform_Feb7`, Files are generated in log2 space

#### Log 10 Files are at Borax: `/usr/workspace/hip/eic/log10_Uniform_03-23`
* Description of different directories is in table below. 
* For same configuration to have sufficient data files are produced in several batches. Files with extension as "_1", "_2" so on are in same configuration but from different batches of production

## ECCE Setup for HCAL
* Absorber:  Tungsten (first 5 layers)  + Fe (59 layers)
* Thickness: Absorber 16 mm , Scintillator = 4 mm
* Total length = (5 + 59) * (16 mm + 4 mm)= 128 cm
* Config File are found [here](https://github.com/bk806714/generate_data/tree/main/eic/hadron_endcap_copy/compact): 
* Data generated with ECAL in front of HCAL
* Continuous for training and discrete for inference

Data can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23/ECCE_HCAL_Files/
## Some saved models (graphnet) for reproducing it later on:
Config: HCAL (4W + 60Fe), Particle= pi(+), ECAL in front of HCAL, Input 4D, Output 2D, model= Graphet
The generation axis is along which axis the particles were fired. If along the proton axis, the data has to be rotated when training the model.
#####  Model path at local UCR GPU: /media/miguel/Elements/ECCE_HCAL/ECCE_ECAL_HCAL_model_theta_10-30/new_models_1Doutput_09-08/results_4D_output2D_hcal_4W_60Fe_graphnet_FromMyDir/ECCE_20231017-1224_graphnet_4D
##### Data Used: hcal_pi+_log10continuous_1GeV-150GeV_10deg-30deg_07-21-23

****** ECCE is our default configuration *************
<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Calo config</th>
    <th>Events</th>
    <th>Energy</th>
   <th><Config Files></th>
   <th><QAPlots></th>
  </tr>
<tr>
    <td>hcal_pi+_log10continuous_1GeV-150GeV_10deg-30deg_07-21-23</td>
    <td>&pi;<sup>+</sup>4 W + 60 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>ECAL+HCAL</td>
    <td>1.1 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1rlKb9gis_sDi_hoiq0nGMyec3xUuFeBQ/view?usp=drive_link">QAPlots</a></td>
  </tr>

<tr>
    <td>hcal_pi+_log10discrete_1GeV-150GeV_10deg-30deg_07-23-23</td>
    <td>&pi;<sup>+</sup>4 W + 60 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>ECAL+HCAL</td>
    <td> 0.5 million </td>
    <td>Discrete </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1Zf8uHTNxg53GOFKQUCOxJlpE9G1U25v5/view?usp=drive_link">QAPlots</a></td>
  </tr>


<tr>
    <td>hcal_only_pi+_log10continuous_1GeV-150GeV_10deg-30deg_08-16-23</td>
    <td>&pi;<sup>+</sup> 4 W + 60 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/14E4HNVRwzOoE3RltcCpbdJsQFlx_lV2c/view?usp=drive_link">QAPlots</a></td>
  </tr>



<tr>
    <td>hcal_only_pi+_0W_64Fe_log10continuous_1GeV-150GeV_10deg-30deg_11-14-23</td>
    <td>&pi;<sup>+</sup> 0 W + 64 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="">Needs plotting</a></td>
  </tr>

<tr>
    <td>insert_10W_54Fe_discrete_electron</td>
    <td>e;<sup>-</sup> 10 W + 54 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td> 3k events</td>
    <td>Fixed at 40 GeV </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="">Needs plotting</a></td>
  </tr>


<tr>
    <td>insert_0W_64Fe_discrete_electron</td>
    <td>e;<sup>-</sup> 0 W + 64 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td> 3k events</td>
    <td>Fixed at 40 GeV </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="">Needs plotting</a></td>
  </tr>



<tr>
    <td>hcal_only_pi+_log10discrete_1GeV-150GeV_10deg-30deg_08-19-23</td>
    <td>&pi;<sup>+</sup> 4 W + 60 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td>1.5 Million events</td>
    <td>Discrete </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1y_7qIR4-YRPSoz8I4aGEeoq8zvYu-q-e/view?usp=drive_link">QAPlots</a></td>
  </tr>

<tr>
    <td>hcal_only_pi0_log10continuous_1GeV-150GeV_10deg-30deg_08-20-23</td>
    <td>&pi;<sup>0</sup> 4 W + 60 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>Only HCAL</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1_HN_AMjwa8JeqYmjIAS2uyJ5xaZVXM7y/view?usp=drive_link">QAPlots</a></td>

<tr>
    <td>hcal_ecal_ECCE_64Fe_pi+_log10continuous_1GeV-150GeV_10deg-30deg_09-27-23</td>
    <td>&pi;<sup>+</sup> 0W + 64 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>ECAL +  HCAL</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1L7E0Qq8wv4RmN9FicEQpkKEkhGG5K0kX/view?usp=drive_link">QAPlots</a></td>
<tr>
    <td>hcal_ecal_ECCE_64Fe_pi+_log10discrete_1GeV-150GeV_10deg-30deg_09-29-23</td>
    <td>&pi;<sup>+</sup> 0W + 64 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>ECAL + HCAL</td>
    <td>0.5 Million events</td>
    <td>Discrete  </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ECCE.xml">hcal_forward_ECCE.xml</a></td>
<td><a href="https://drive.google.com/file/d/1LgLyLS90EOgmsZ3ZxnYBNYjZ_gmFsnvr/view?usp=drive_link">QAPlots</a></td>
<tr>
<tr>
    <td>insert_pi+_log10continuous_1GeV-150GeV_2.3deg-4.25deg_10-3-23</td>
    <td>&pi;<sup>+</sup>10 W + 54 Fe</td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + HCAL</td>
    <td>1. 2 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a href="https://drive.google.com/file/d/1vv13LbYVmPmws-2fRwo4FO4uiRyKR6GD/view?usp=drive_link">QAPlots</a></td>
<tr>

<tr>
    <td>insert_pi+_log10discrete_1GeV-150GeV_2.3deg-4.25deg_11-10-23</td>
    <td>&pi;<sup>+</sup>10 w + 54 Fe</td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + HCAL</td>
    <td>0.3 Million events</td>
    <td>Discrete </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a href="https://drive.google.com/file/d/1cHKfPascWQnMgdkeaHgcEeVGWeGmpvvS/view?usp=drive_link">QAPlots</a></td>
<tr>
<tr>
    <td>insert_64Fe_pi+_log10continuous_1GeV-150GeV_2.3deg-4.25deg_10-8-23</td>
    <td>&pi;<sup>+</sup>0 w + 64 Fe</td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + HCAL</td>
    <td>1. 2 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a href="https://drive.google.com/file/d/1AM6Zhd2c09xDQ3GZekfki7wxhFYwXDDg/view?usp=drive_link">QAPlots</a></td>
<tr>
<tr>
    <td>insert_64Fe_pi+_log10discrete_1GeV-150GeV_2.3deg-4.25deg_10-8-23</td>
    <td>&pi;<sup>+</sup>0 w + 64 Fe</td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + HCAL</td>
    <td>0.5 Million events</td>
    <td>Discrete </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a href="https://drive.google.com/file/d/1E-_pSIOR9_kdqHU4mZBNzg7nTCHW-7lW/view?usp=drive_link">QAPlots</a></td>
<tr>

<tr>
    <td>alldetectors_insert0W64Fe_pi+_log10continuous_1GeV-150GeV_2.3deg-4.25deg_11-16-23</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + ECAL insert + HCAL (4W+60Fe) + HCAL insert (0W+64Fe)</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/f5d15b2339d5b796f51e9f49e5741b794271d31e">eic_geometry</a></td>
<td>Need QA plots</a></td>
<tr>

<tr>
    <td>alldetectors_insert0W64Fe_pi+_log10discrete_1GeV-100GeV_2.3deg-4.25deg_11-16-23</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + ECAL insert + HCAL (4W+60Fe) + HCAL insert (0W+64Fe)</td>
    <td>0.5 Million events</td>
    <td>Discrete </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/f5d15b2339d5b796f51e9f49e5741b794271d31e">eic_geometry</a></td>
<td>Need QA plots</a></td>
<tr>

<tr>
    <td>alldetectors_insert10W54Fe_pi+_log10continuous_1GeV-150GeV_2.3deg-4.25deg_11-18-23</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + ECAL insert + HCAL (4W+60Fe) + HCAL insert (10W+54Fe)</td>
    <td>1.5 Million events</td>
    <td>Continuous </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/f5d15b2339d5b796f51e9f49e5741b794271d31e">eic_geometry</a></td>
<td>Need QA plots</a></td>
<tr>

<tr>
    <td>alldetectors_insert10W54Fe_pi+_log10discrete_1GeV-100GeV_2.3deg-4.25deg_11-18-23</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>ECAL + ECAL insert + HCAL (4W+60Fe) + HCAL insert (10W+54Fe)</td>
    <td>0.8 Million events</td>
    <td>Discrete </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/f5d15b2339d5b796f51e9f49e5741b794271d31e">eic_geometry</a></td>
<td>Need QA plots</a></td>
<tr>

<tr>
    <td>Needs to be generated</td>
    <td>&pi;<sup>+</sup>0 W + 64 Fe</td>
    <td>10 - 30  deg</td>
    <td>proton axis</td>
    <td>No  ECAL + HCAL only</td>
    <td>1.5 Million events</td>
    <td>Continuous + Discrete</td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a "aa">QAPlots</a></td>
<tr>
<tr>
   

<tr>
    <td>Needs to be generated</td>
    <td>&pi;<sup>+</sup>0 W + 64 Fe</td>
    <td>2.3 - 4.25  deg</td>
    <td>proton axis</td>
    <td>No  ECAL + HCAL only</td>
    <td>1.5 Million events</td>
    <td>Continuous + Discrete</td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a "aa">QAPlots</a></td>
<tr>
<tr>
    <td>Needs to be generated</td>
    <td>&pi;<sup>+</sup>10 W + 54 Fe</td>
    <td>2.3 - 4.25 deg</td>
    <td>proton axis</td>
    <td>No  ECAL Only HCAL</td>
    <td>0.5 Million events</td>
    <td>Continuous + Discrete </td>
<td><a href="https://github.com/eiccodesign/eic_geometry/tree/5cc7c7492e76041627b2ff1cb862c6fc90143830">eic_geometry</a></td>
<td><a "aa">QAPlots</a></td>
<tr>

</table>



### HCAL FILES PARTICLE FALLS IN THE HCAL
* HCAL INSERT  + HCAL ARE IN SIMULATION
<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
<th>Calo configuration</th>
  </tr>
  <tr>
    <td>log10_pi+_discrete_17deg_100_6k_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
    <td>Discrete Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>

</tr>

  <tr>
    <td>log10_pi+_discrete_17deg_100_6k_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Discrete Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>

  </tr>
<tr>
    <td>log10_pi+_discrete_17deg_100_6k_3</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Discrete Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_discrete_17deg_20_20k</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 20 files each 20k events</td>
    <td>Discrete Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr class="blank_row">
    <td colspan="5"></td>
</tr>
<td style="background-color: grey;"></td>
<tr>
    <td>log10_pi+_Uniform_0-140 GeV_17deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_3</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_100_6k_2-40deg_4</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>2 - 40 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_discrete_17deg_1</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Discrete Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_e-_discrete_17deg_2</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Discrete Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_1</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>10 -30 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_2</tdA>
    <td>&pi;<sup>+</sup></td>
    <td>10 - 30 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>


<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_Uniform_0-95_17deg_1</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>

<tr>
    <td>log10_e-_Uniform_0-95_17deg_2</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
<tr>
    <td>log10_e-_Uniform_0-95_17deg_2</tdA>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
   <td>Continuous Energy</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>



</table>

### Data for HCAL INSERT (particle falls in HCAL INSERT ACCEPTANCE (DETECTOR IN SIMULATION HCAL and HCAL INSERT) 
* Log 10 Files which can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23
<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
<th>Calo configuration</th>
    <th></th>
  </tr>
  <tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_insert.xml">hcal_forward_insert.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_2</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_insert.xml">hcal_forward_insert.xml</a></td>
  </tr>
<tr>
    <td>log10_pi+_uniform_2.83deg_100_6k_3</td>
    <td>&pi;<sup>+</sup></td>
    <td>2.83 deg</td>
    <td>proton axis</td>
    <td> 100 files each 6k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_insert.xml">hcal_forward_insert.xml</a></td>
  </tr>
<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_e-_uniform_2.83deg_100_10k_1</td>
    <td>e<sup>-</sup></td>
    <td>2.83 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_insert.xml">hcal_forward_insert.xml</a></td>
  </tr>
<tr>
    <td>log10_e-_uniform_2.83deg_100_10k_2</td>
    <td>e<sup>-</sup></td>
    <td>2.83 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_insert.xml">hcal_forward_insert.xml</a></td>
  </tr>
</table>
### Data for  ECAL + HCAL 
* Log 10 Files which can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23

<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
<th>Calo configuration</th>
    <th></th>
  </tr>

<tr>
    <td>log10_pi+_152_10k_17deg_ECAL_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
  </tr>

<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_pi+_100_10k_10-30deg_ECAL_1</td>
    <td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
  </tr>

<tr>
    <td>log10_pi+_100_10k_10-30deg_ECAL_2</td>
    <td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
  </tr>
<tr>
<td>log10_pi+_100_10k_10-30-deg_ECAL_updated_1</td>
<td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td>proton axis</td>
    <td> 164 files each 10k events</td>
    <td>Continuous Energy </td>
 
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
 </tr>

<tr>
<td>log10_pi+_100_6k_10_30deg_ECAL_discrete</td>
<td>&pi;<sup>+</sup></td>
    <td>10-30 deg</td>
    <td>proton axis</td>
    <td> 100 files each 10k events</td>
    <td>Discrete Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
  </tr>

<tr>
<td>log10_neutron_100_10k_10-30deg_ECAL_continuous</td>
<td>neutron</td>
    <td>10-30 deg</td>
    <td>proton axis</td>
    <td> 260 files each 6k events</td>
    <td>Continuous Energy </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a> and 
<a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a>
</td>
  </tr>
<table>

### Data for computing MIP of ECAL (Data has only ECAL)
* Constant Energy 20 GeV, can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23

<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
    <th>Calo configuration</th>
  </tr>

<tr>
    <td>log10_20GeV_mu-_Ecal_Only_10_5k_17deg</td>
    <td>&mu;<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 10 files each 5k events</td>
    <td>Fixed energy 20 GeV </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a></td>
  </tr>


<tr class="blank_row">
    <td colspan="3"></td>
</tr>
<tr>
    <td>log10_20GeV_e-_Ecal_Only_20_5k_17deg</td>
    <td>e<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 20 files each 5k events</td>
    <td>Fixed energy 20 GeV </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/ecal/ecal_forward_homogeneous.xml/">ecal_forward_homogeneous.xml</a></td>
  </tr>
</table>


### Data for computing MIP of HCAL (Data has only HCAL)
* Constant Energy 20 GeV, can be found at Borax: /usr/workspace/hip/eic/log10_Uniform_03-23

<table>
  <tr>
    <th>Directory</th>
    <th>Particle</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
<th>Calo configuration</th>
  </tr>

<tr>
    <td>log10_20GeV_mu-_Hcal_Only_10_5k_17deg</td>
    <td>&mu;<sup>-</sup></td>
    <td>17 deg</td>
    <td>proton axis</td>
    <td> 10 files each 5k events</td>
    <td>Fixed energy 20 GeV </td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/hadron_endcap_copy/compact/hcal/hcal_forward_ATHENA.xml">hcal_forward_ATHENA.xml</a></td>
  </tr>
</table>
