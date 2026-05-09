# Inputs

Other than built-in modules, the packages required for this program are: `numpy`, `tqdm`, `ctypes`, and `fftw`. All of these can be installed with `conda` or another package manager of your choice.

To build the functions written in C:
```
cd csearch/src
gcc -O2 -march=native -ffast-math -shared -fPIC -o fourierinterp.so fourierinterp.c -I$CONDA_PREFIX/include -L$CONDA_PREFIX/lib -lfftw3 -lm
```
Different flags during the compile will likely result in slightly different performance, especially on `speed_test.py`.

You can run `c_coherent search` with the following command:
```
coherent_search.py [-o OUTPUT_FILE_NAME] [flags] [FFTFILE]
```
Before you run the search, make sure that your file is barycentered and that rednoise and interference have been removed. These steps can be done with `PRESTO`. Example files are available in the examples directory and were made with `makedata` from `PRESTO`. If no output file is specified, the candidates will print to `stdout`.
The only argument is the fftfile.

The possible flags are:
```
  -h, --help            show the help message and exit
  -t THRESHOLD, --threshold THRESHOLD
                        signal-to-noise cutoff for picking candidates (default = 8)
  -o OUTPUTFILENM, --outputfilenm OUTPUTFILENM
                        output filename to record candidates
  -n NHARMS, --nharms NHARMS
                        number of harmonics to sum, must be a power-of-two (default = 32)
  --ncands NCANDS       maximum number of candidates to return (default = 100)
  --lobin LOBIN         lowest frequency bin to search (default = 100)
  --lofreq LOFREQ       lowest frequency (in Hz) to search (default = 0.1)
  --hifreq HIFREQ       highest frequency (in Hz) to search (default = 100.0)
  --hidr HIDR           fourier bin resolution at highest harmonic (default = 0.5)
  --numbetween NUMBETWEEN
                        number of points to interpolate between fourier bins (default = 16)
  --fftlen FFTLEN       number of bins in FFTs for fourier interpolation (default = 16384)
  --noremove            do not filter duplicate or harmonically-related candidates
```