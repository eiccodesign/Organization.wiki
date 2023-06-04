# We have two different setting in simulation: Data with HCAL only (no ECAL), and another with ECAL in front of HCAL
<table>
  <tr>
    <th>Directory</th>
    <th>Model Type</th>
    <th>Data File Used</th>
    <th>Input Type</th>
    <th>Train Loss</th>
    <th>Val Loss</th>
    <th>N Train Events (in Million)</th>
    <th></th>
  </tr>

<tr>
    <td colspan="7"> <strong> HCAL Only (No ECAL infront), Fixed Angle [17 deg (HCAL), 2.83 HCALI], &pi; <sup>+</sup>, Regression=Energy, Arch: 4 Layers, lr=1e-3, latent size=64  </strong></td>
  </tr>
<tr>
    <td rowspan="1">HCAL_Only_Fixed_Angle/<br>results_4D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_Uniform_0-140Gev_17deg_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">HCAL_Only_Fixed_Angle/<br>results_4D_size64_lre3_4Lay_pp_mae</td>
    <td>Deep Sets</td>
    <td>log10_pi+_Uniform_0-140Gev_17deg_1</td>
    <td>4D, MAE </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">HCAL_Only_Fixed_Angle/<br>results_4D_size64_lre3_4Lay_pp_mae_hcali</td>
    <td>Deep Sets</td>
    <td>log10_pi+_uniform_2.83deg_100_6k_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">HCAL_Only_Fixed_Angle/<br>results_4D_size64_lre3_4Lay_pp_mae_hcali</td>
    <td>Deep Sets</td>
    <td>log10_e-_Uniform_0-95GeV_17deg_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

DONE DONE DONE. DONE. DONE 
<tr>
    <td colspan="7" style="text-align: center;"> <strong> HCAL Only (No ECAL infront), Angle (10-30 deg), &pi; <sup>+</sup> Reg= Energy</strong></td>
<tr>
<tr>
    <td rowspan="1">HCAL_Only_range_angle/<br>results_4D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">HCAL_Only_range_angle/<br>results_3D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>3D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">HCAL_Only_range_angle/<br>results_2D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>2D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">HCAL_Only_range_angle/<br>results_1D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>1D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
DONE DONE DONE DONE DONE DONE DONE DONE DONE DONE DONE DONE DONE DONE 
<tr>
    <td colspan="7" style="text-align: center;"> <strong> HCAL + ECAL, Fixed Angle (17 deg), &pi; <sup>+</sup> Reg= Energy and Theta </strong></td>
<tr>


<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_3D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>3D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_2D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>2D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_1D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>1D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size64_lre5_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D lr=e<sup>-5</sup> </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size64_lre4_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D lr=e<sup>-4</sup> </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size128_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D lr=e<sup>-3</sup>, size = 128 </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size128_lre3_8Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D lr=e<sup>-3</sup>, size = 128, 8 layers </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_Fixed_angle/<br>results_4D_size64_lre3_8Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_17deg_ECAL_1</td>
    <td>4D lr=e<sup>-3</sup>, size = 64, 8 layers </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>


DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE 

<tr>
    <td colspan="7"><strong>ECAL in front of HCAL, Angle (10 -30 deg), &pi; <sup>+</sup> , Regression=Energy and Theta </strong></td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_range_angle/<br>results_4D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_10-30-deg_ECAL_updated_1</td>
    <td>4D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_range_angle/<br>results_3D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_10-30-deg_ECAL_updated_1</td>
    <td>3D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_range_angle/<br>results_2D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_10-30-deg_ECAL_updated_1</td>
    <td>2D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>

<tr>
    <td rowspan="1">ECAL_HCAL_range_angle/<br>results_1D_size64_lre3_4Lay_pp_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_100_10k_10-30-deg_ECAL_updated_1</td>
    <td>1D </td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE DONE DONE DONE. DONE. DONE 

 <tr>
    <td>DeepSets_4D_LogUniform_17deg</td>
    <td>Deep Sets, GNN, or DNN</td>
    <td>log10_pi+_100_10k_10-30deg_1</td>
    <td>Cell [1-4]D, or N Layers</td>
    <td> 5e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
 

  </tr>
</tr>
  
