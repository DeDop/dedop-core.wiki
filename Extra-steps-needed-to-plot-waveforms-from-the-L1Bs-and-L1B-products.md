* L1BS

In the L1Bs we would have for each record "look_i_samples_ku" and "look_q_samples_ku" variables with the following dimensions:
- nl_dimension: ~256 as default value
- ns_dimension: 128 as default value

They can be imagined as two matrixes with 256x128 values each one.

1-The first step is to scale each of the variables for its scaling factor.

_**look_i_scaled_samples_ku = look_i_samples_ku * i_scale_factor_ku**_
_**look_q_scaled_samples_ku = look_q_samples_ku * q_scale_factor_ku**_


2-We have to combine the I and the Q matrixes forming the complex matrix following:

 _**look_complex_samples_ku = look_i_samples_ku + i * look_q_samples_ku**_

where "**i**" is the complex number (resulting from the square root of -1).


3-An fft in the range domain, ns_dimension, need to be done for each of the rows of the complex matrix.

_**look_fft_samples_ku = fft(look_complex_samples_ku, ns_dimension)**_

The same number of samples (ns_dimension) as the input variable can be set for the output variable of the fft function.  
The output of the fft function needs to output the look_fft_samples_ku properly centered. In the matlab one we need to perform a shift of ns_dimension/2 samples. 


4-As the "look_fft_samples_ku" are still complex values, the final step will be to perform the absolute value and the square. 

 _**look_power_samples_ku = abs(look_fft_samples_ku^2)**_

Just to have a guide, in Matlab we normally execute this line for each record so we perform all the steps at the same time:
_mesh((abs(fftshift(fft(((look_i_samples_ku * i_scale_factor_ku)+ i*(look_q_samples_ku * q_scale_factor_ku)).',ns_dimension),1))).^2))_


5-Then the last one would be plot the matrix _**look_power_samples_ku**_



* L1B

From the L1B we would have for each record the "i2q2_meas_ku_l1b_echo_sar_ku" variable with the following dimensions:
- ns_dimension: 128 as default value

1-The only thing we need to do here is scaling the waveforms
 _**i2q2_meas_scaled_ku_l1b_echo_sar_ku = i2q2_meas_ku_l1b_echo_sar_ku * waveform_scale_factor_l1b_echo_sar_ku**_

2-Then the last one would be plot the vector _**i2q2_meas_scaled_ku_l1b_echo_sar_ku**_