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
    <td colspan="7" style="text-align: center;"> <strong style="display: inline-block; width: 100%;"> HCAL Only (No ECAL infront), Fixed Angle (17 deg), &pi; <sup>+</sup> </strong></td>
  </tr>
<tr>
    <td rowspan="1">ECAL_HCAL_1output/<br>results_4D_continuous_3Fol_64_e3_4Lay_pp_cut_mse</td>
    <td>Deep Sets</td>
    <td>log10_pi+_Uniform_0-140Gev_17deg_1</td>
    <td>Cell 4D, 4 Layers, lr=1e-3</td>
    <td> 1e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
  </tr>
<tr>
    <td colspan="7"><strong>HCAL Only (No ECAL in front), Fixed Angle (17 deg), &pi; <sup>+</sup> </strong></td>
  </tr>
 <tr>
    <td>DeepSets_4D_LogUniform_17deg</td>
    <td>Deep Sets, GNN, or DNN</td>
    <td>Name of data file used, should match Data wiki entry</td>
    <td>Cell [1-4]D, or N Layers</td>
    <td> 5e^-3</td>
    <td> 5.1e^-3</td>
    <td>1</td>
 </tr>
</tr>
  
