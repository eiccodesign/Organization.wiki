The copy of the cofiguration can be found [here ](https://github.com/bk806714/generate_data/tree/main/eic/zdc_config_files): 
* Data directory are present at borax cluster: /usr/workspace/hip/eic/zdc_data/
* At UCR local gpu: /media/miguel/Elements/zdc_data/
## Some saved models (graphnet) for reproducing it later on:
Config: HCAL (64Fe),ZDC , Particle= neutron, Input 4D, Output 2D, model= Graphet, Events with theta <4 mrad were selected

The generation axis is along which axis the particles were fired. If along the proton axis, the data has to be rotated when training the model.
#####  Model path at local UCR GPU:
/media/miguel/Elements/bishnu/zdc_models/results_4D_output2D_ZDC_64Fe_graphnet_FromMyDir_theta_lt4/ECCE_20231014-1641_graphnet_4D
##### Data Used: zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_08_18

<table>
  <tr>
    <th>Directory</th>
    <th>HDF5 File</th>
    <th>Particle and absorber</th>
    <th>Angle</th>
    <th>Generation axis</th>
    <th>Events</th>
    <th>Energy</th>
<th>Readout</th>
<th>configuration</th>
<th>QA Plots</th>

<tr>
    <td>zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.3deg_staggered_h4_01_26_2024</td>
    <td></td>
    <td>neutron (ZDC Fe)</td>
    <td>0.0 deg - 0.3 deg</td>
    <td>e- axis</td>
    <td> 1.5 million events</td>
    <td> Continuous energy 10 GeV - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/176GIl5NYJ6Kvlpwr7m8fmu7dddk_gGOp/view?usp=drive_link">QA plots</a></td></a></td>
</tr>
 

  <tr>
    <td>zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h3_08-23-23</td>
<td> </td>
    <td>neutron (ZDC Fe)</td>
    <td>0.0 deg -0.5 deg</td>
    <td>e- axis</td>
    <td> 1.5 million events</td>
    <td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h3</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h3.xml">zdc_staggered_h3</a></td>
<td><a href="https://drive.google.com/file/d/1RaPHQHEbbezzF8bmHDvIX2PwybEtoMvE/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
    <td>zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.3deg_unstaggered_01_29_2024</td>
<td> </td>
    <td>neutron (ZDC Fe) </td>
    <td>0.0 deg - 0.3 deg</td>
    <td>e- axis</td>
    <td> 1.5 million events</td>
    <td>Continuous energy 10 - 300 GeV </td>
<td>unstaggered</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_unstaggered.xml">zdc_unstaggered</a></td>
<td><a href="https://drive.google.com/file/d/19VfXMurmT5b1S13iXxQXJOcChInc1TFi/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
    <td>zdc_neutron_log10discrete_10GeV-300GeV_0.0deg-0.3deg_unstaggered_01_29_2024</td>
<td> </td>
    <td>neutron (ZDC Fe) </td>
    <td>0.0 deg - 0.3 deg</td>
    <td>e- axis</td>
    <td> 0.5 million events</td>
    <td>Continuous energy 10 - 300 GeV </td>
<td>unstaggered</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_unstaggered.xml">zdc_unstaggered</a></td>
<td><a href="https://drive.google.com/file/d/1FOCPHXgfFIZHGS9JspdA4ye1_hzgW_Dn/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
    <td>zdc_neutron_log10discrete_10GeV-300GeV_0.0deg-0.3deg_staggered_h4_01_26_2024</td>
<td> </td>
    <td>neutron (ZDC Fe)</td>
    <td>0.0 deg - 0.3 deg</td>
    <td>e- axis</td>
    <td> 0.5 million events</td>
    <td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/1VsUrIG6sPxYlpWITjtVl8RbRQARMJJ4c/view?usp=drive_link">QA plots</a></td></a></td>
</tr>
  
<tr>
    <td>zdc_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_square_07-05</td>
<td> </td>
    <td>neutron (ZDC Fe)</td>
    <td>0.0 deg - 0.5 deg</td>
    <td>proton axis</td>
    <td> 1 million events</td>
    <td> Continuous energy 10 GeV - 300 GeV </td>
<td>5 cm x 5 cm squares</td>
<td><a href="https://github.com/rymilton/eic_endcap_insert/commit/960320f03ad1991334306f4e9f6240149fcefd27">zdc_square_readout</a></td>
<td><a href="https://drive.google.com/file/d/1ObbR64GnPweEN1G1xREoA32HzADAR16x/view?usp=drive_link">QA plots</a></td></a></td>
</tr>


<tr>
    <td>zdc_neutron_log2discrete_4GeV-256GeV_0.0deg-0.5deg_square_07-05</td>
<td> </td>
    <td>neutron (ZDC Fe)</td>
    <td>0.0 deg - 0.5 deg</td>
    <td>proton axis</td>
    <td> 1 million events</td>
    <td> Discrete energy 4 GeV - 256 GeV (2^N GeV)</td>
<td>5 cm x 5 cm squares</td>
<td><a href="https://github.com/rymilton/eic_endcap_insert/commit/960320f03ad1991334306f4e9f6240149fcefd27">zdc_square_readout</a></td>
<td><a href="https://drive.google.com/file/d/1HiHTa-P1uaBPdo1N1hpqgjWk5Kx2Aucq/view?usp=drive_link">QA plots</a></td></a></td>
</tr>


<tr>
    <td>zdc_Pb_neutron_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_09_23</td>
<td> </td>
    <td>neutron (ZDC Pb)</td>
    <td>0.0 deg - 0.5 deg</td>
    <td>e- axis</td>
    <td> 1.2 million events</td>
    <td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/1lA50TibwxYQz6BIm6BqwDJ7-Ijxn0TFT/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
    <td>zdc_Pb_neutron_log10discrete_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_09_23</td>
<td> </td>
    <td> neutron (ZDC Pb)</td>
    <td>0.0 deg - 0.5 deg</td>
    <td>e- axis</td>
    <td> 0.5 million events</td>
    <td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/1DEa3WcQfSdnQ7B0KTk2JcKe8RTrH5ZVB/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
    <td>zdc_pi0_log10continuous_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_11_19_23</td>
<td> </td>
    <td>&pi;<sup>0</sup>  (ZDC Fe)</td>
    <td>0.0 deg - 0.5 deg</td>
    <td>e- axis</td>
    <td> 1.5 million events</td>
    <td> Continuous energy 10 GeV - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/15AGlBHJoWFKkoR_zCiFn1UrkZccwQVvn/view?usp=drive_link">QA plots</a></td></a></td>
</tr>

<tr>
<td>zdc_pi0_log10discrete_10GeV-300GeV_0.0deg-0.5deg_staggered_h4_11_19_23</td>
<td> </td>
<td>&pi;<sup>0</sup> (ZDC Fe)</td>
<td>0.0 deg -0.5 deg</td>
<td>e- axis</td>
<td> 0.7 million events</td>
 <td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h3</a></td>
<td><a href="https://drive.google.com/file/d/1vK8gYyONDe1cn_q_NrkgwO6do4aWauok/view?usp=drive_link">QA plots</a></td></a></td>
</tr>


<tr>
<td>zdc_gamma_log10continuous_10_300GeV_0-0.23deg_staggered_h4_11_23</td>
<td> </td>
<td>&gamma;(ZDC Fe)</td>
<td>0.0 mrad - 4 mrad</td>
<td>e- axis</td>
<td> 1.5 million events</td>
 <td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="">Need update</a></td></a></td>
</tr>



<tr>
<td>zdc_gamma_log10discrete_10_300GeV_0-0.23deg_staggered_h4_11_23</td>
<td> </td>
<td>&gamma;(ZDC Fe)</td>
<td>0.0 mrad - 4 mrad</td>
<td>e- axis</td>
<td> 0.5 million events</td>
 <td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a></td>
<td><a href="https://drive.google.com/file/d/1gTVNPVDyiuokJWR7UB-VdTwpo-5W-6au/view?usp=drive_link">QA plots</a></td></a></td>
</tr>



<td>zdc_gamma_log10continuous_10_300GeV_0-0.23deg_unstaggered_11_23</td>
<td> </td>
<td>&gamma;(ZDC Fe)</td>
<td>0.0 mrad - 4 mrad</td>
<td>e- axis</td>
<td> 1.5 million events</td>
 <td>Continuous energy 10 - 300 GeV </td>
<td>Unstaggered</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_unstaggered.xml">zdc_untaggered</a></td>
<td><a href="">Need update</a></td></a></td>
</tr>




<tr>
<td>zdc_gamma_log10discrete_10_300GeV_0-0.23deg_unstaggered_11_23</td>
<td> </td>
<td>&gamma;(ZDC Fe)</td>
<td>0.0 mrad - 4 mrad</td>
<td>e- axis</td>
<td> 0.5 million events</td>
 <td>Discrete energy 10 - 300 GeV </td>
<td>Unstaggered</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_unstaggered.xml">zdc_untaggered</a></td>
<td><a href="https://drive.google.com/file/d/19m7N8yH3vVUkfK3ukfvAWRiER0OY9EMa/view?usp=drive_link">QA plots</a></td></a></td>
</tr>



<tr>
<td>zdc_lyso_neutron_log10continuous_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_20</td>
<td> </td>
<td>neutron;(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 1.5 million events</td>
<td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>



<tr>
<td>zdc_lyso_neutron_log10discrete_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_20</td>
<td> </td>
<td>neutron;(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 0.5 million events</td>
<td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>

<tr>
<td>zdc_lyso_gamma_log10continuous_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_21</td>
<td> </td>
<td>&gamma;(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 1.5 million events</td>
<td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>


<tr>
<td>zdc_lyso_gamma_log10discrete_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_21</td>
<td> </td>
<td>&gamma;(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 0.5 million events</td>
<td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>

<tr>
<td>zdc_lyso_pi0_log10continuous_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_29</td>
<td> </td>
<td>&pi;<sup>0</sup>(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 1.5 million events</td>
<td>Continuous energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>


<tr>
<td>zdc_lyso_pi0_log10discrete_10GeV-300GeV_0.0deg-0.286deg_staggered_h4_11_29</td>
<td> </td>
<td>&pi;<sup>0</sup>(LYSO ZDC + ZDC Fe)</td>
<td>0.0 deg - 0.286 deg</td>
<td>e- axis</td>
<td> 0.5 million events</td>
<td>Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="https://github.com/bk806714/generate_data/blob/main/eic/zdc_config_files/xml/zdc_staggered_h4.xml">zdc_staggered_h4</a>, <a href="https://github.com/eic/epic/blob/5877509602a4c27164c1821230f3f6da728ca7f5/compact/far_forward/ZDC_Crystal_LYSO.xml">LYSO ECal</a> </td>
<td>Need QA plots</td>
</tr>

<tr>
<td>Need to be generated Unstaggered photon </td>
<td>Neutron;(ZDC Fe)</td>
<td>0.0 deg -0.5 deg</td>
<td>e- axis</td>
<td> 0.7 million events</td>
 <td>Discrete energy only 10 - 300 GeV </td>
<td>Unstaggered</td>
<td><a href="">zdc_untaggered</a></td>
<td><a href="aa">QA plots</a></td></a></td>
</tr>
<tr>
<td>Need to ge generated staggered h3 discrete neutron </td>
<td>Neutron;(ZDC Fe)</td>
<td>0.0 deg -0.5 deg</td>
<td>e- axis</td>
<td> 0.7 million events</td>
 <td>Discrete energy only 10 - 300 GeV </td>
<td>staggered_h3</td>
<td><a href="">zdc_staggered_h</a></td>
<td><a href="aa">QA plots</a></td></a></td>
</tr>
<td>Need to be generated staggered h4 pi0 </td>
<td>&pi;<sup>0</sup>;(ZDC Fe)</td>
<td>0.0 deg -0.5 deg</td>
<td>e- axis</td>
<td> 1.5/0.5 million events</td>
 <td>Continuous/Discrete energy 10 - 300 GeV </td>
<td>staggered_h4</td>
<td><a href="">zdc_staggered_h</a></td>
<td><a href="aa">QA plots</a></td></a></td>
</tr>
</table>