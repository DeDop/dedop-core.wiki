* L1BS

In the L1Bs we would have for each record "look_i_samples_ku" and "look_q_samples_ku" variables with the following dimensions:
- nl_dimension: ~256 as default value
- ns_dimension: 128 as default value

They can be imagined as two matrixes with 256x128 values each one.

1. We have to combine the I and the Q matrixes forming the complex matrix following:

 **look_complex_samples_ku = look_i_samples_ku + i*look_q_samples_ku**

where "**i**" is the complex number (resulting from the square root of -1).

((abs(fftshift(fft(squeeze(L1BS.beam_geo_corr(i_surf,:,:)).',N_samples_sar_chd*zp_fact_range_cnf),1))).^2))

2. An fft in the range domain, ns_dimension, need to be done for each of the rows of the complex matrix.
 **look_fft_samples_ku = fft(look_complex_samples_ku, ns_dimension)**

The same number of samples (ns_dimension) as the input variable can be set for the output variable of the fft function.  
If 


