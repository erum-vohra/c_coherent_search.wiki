#### `coherent_search.py`
The main program outputs a list of pulsar candiates. Each will be reported with the frequency they were found at, along with their signal-to-noise ratio. 

### Example Scripts
#### `simple_coherent_fold.py`
Using the function `finterp_FFT`, this script is able fold the fftfile to get a pulse profile. It is able to calculate the harmonics, along with the bins they are in, and outputs plots of the pulse profile and the intensity in each profile bin. With the example data, the script is able to recover the best profile.

#### `interp_accuracy.py`
This script checks the accuracy of the Fourier interpolation.

#### `speed_test.py`
This program measures how long 

### Tests
#### `test_get_finterp_coeffs` 
#### `test_get_nearby_fourier_bins`
#### `test_fourier_interp`
