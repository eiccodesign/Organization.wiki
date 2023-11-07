##### Models can be found in the UCR local GPU path: /media/miguel/Elements/bishnu/Graphnet_models_Nov_2023/
##### Training and inference Files For HCAL/INSERT can be found in the UCR local GPU path: /media/miguel/Elements/ECCE_HCAL/
##### Training and inference Files For ZDC can be found in the UCR local GPU path:  /media/miguel/Elements/zdc_data/
##### Training description:
* MAE loss, 70 Epochs, learning rate 1e<sup>-3</sup>, Graphnet  

<table>
<tr>
<th>Detector</th>
<th>Particle</th>
<th>Z Seg</th>
<th>Model Type</th>
<th>Output dim</th>
<th>ECAL status</th>
<th>Absorbers</th>
<th>Model Directory</th>
<th>Preprocessed data</th>
<th>Training Files</th>
<th>Inference Files</th>
</tr>


<tr>
<td>HCAL</td>
<td>&pi;<sup>+</sup></td>
<td>64</td>
<td>Graphnet</td>
<td> 3D</td>
<td> Yes </td>
<td>4W + 60 Fe</td>
<td>results_4D_output3D_hcal_4W_60Fe_graphnet/ECCE_20231104-1042_graphnet_4D</td>
<td>preprocessed_input4D_output3D_hcal_4W_60Fe_pi+_graphnet </td>
<td>hcal_pi+_log10continuous_1GeV-150GeV_10deg-30deg_07-21-23</td>
<td>hcal_pi+_log10discrete_1GeV-150GeV_10deg-30deg_08-23-23</td>
</tr>

 
<tr>
<td>HCAL</td>
<td>&pi;<sup>+</sup></td>
<td>64</td>
<td>Graphnet</td>
<td> 3D</td>
<td> Yes </td>
<td>0W + 64 Fe</td>
<td>results_4D_output3D_hcal_0W_64Fe_graphnet/ECCE_20231104-0738_graphnet_4D</td>
<td>preprocessed_input4D_output3D_hcal_0W_64Fe_pi+_graphnet </td>
<td>hcal_ecal_ECCE_64Fe_pi+_log10continuous_1GeV-150GeV_10deg-30deg_09-27-23</td>
<td>hcal_ecal_ECCE_64Fe_pi+_log10discrete_1GeV-150GeV_10deg-30deg_09-29-23</td>
</tr>






<tr>
<td>HCAL</td>
<td>&pi;<sup>+</sup></td>
<td>8Z</td>
<td>Graphnet</td>
<td> 3D</td>
<td> Yes </td>
<td>4W + 60 Fe</td>
<td>results_4D_output3D_Hcal_4W_60Fe_zseg8/ECCE_20231105-2112_graphnet_4D</td>
<td>preprocessed_input4D_output3D_Hcal_4W_60Fe_zseg8 </td>
<td>hcal_pi+_log10continuous_1GeV-150GeV_10deg-30deg_07-21-23</td>
<td>hcal_pi+_log10discrete_1GeV-150GeV_10deg-30deg_08-23-23</td>
</tr>

 
<tr>
<td>HCAL</td>
<td>&pi;<sup>+</sup></td>
<td>8Z</td>
<td>Graphnet</td>
<td> 3D</td>
<td> Yes </td>
<td>0W + 64 Fe</td>
<td>results_4D_output3D_Hcal_0W_64Fe_zseg8/ECCE_20231105-2110_graphnet_4D</td>
<td>preprocessed_input4D_output3D_Hcal_0W_64Fe_zseg8 </td>
<td>hcal_ecal_ECCE_64Fe_pi+_log10continuous_1GeV-150GeV_10deg-30deg_09-27-23</td>
<td>hcal_ecal_ECCE_64Fe_pi+_log10discrete_1GeV-150GeV_10deg-30deg_09-29-23</td>
</tr>


<tr>
<td>ZDC H4(staggered)</td>
<td>Neutron</td>
<td>64</td>
<td>Graphnet</td>
<td> 3D</td>
<td> No </td>
<td> 64Fe </td>
<td>results_4D_output3D_neutron_zdc_64Fe_graphnet/ECCE_20231105-1002_graphnet_4D</td>
<td>preprocessed_input4D_output3D_neutron_zdc_64Fe_graphnet </td>
<td>zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_08_18</td>
<td>zdc_neutron_log10discrete_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_08_29</td>    
  </tr>

<tr>
<td>ZDC H4(staggered)</td>
<td>Neutron</td>
<td>64</td>
<td>Graphnet</td>
<td> 3D</td>
<td> No </td>
<td>64 Pb</td>
<td>results_4D_output3D_neutron_zdc_64Pb_graphnet/ECCE_20231105-1005_graphnet_4D</td>
<td>preprocessed_input4D_output3D_neutron_zdc_64Pb_graphnet</td>
<td>zdc_Pb_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_09_23</td>
<td>zdc_Pb_neutron_log10discrete_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_09_23</td>
 </tr>

</tr>
  
