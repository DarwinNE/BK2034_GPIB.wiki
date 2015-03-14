Welcome to the BK2034_GPIB wiki!

The Brüel & Kjaer 2034 is a professional double-channel FFT audio spectrum analyzer.
It represented the state-of-the-art of 1982 technology and it has some quite interesting features, useful even today.

This project collects some programs useful to control the B&K 2034 via GPIB (IEEE488).

== octave.c ==

Third-octave analysis with B&K 2034 via GPIB

Davide Bucci, 2015

This software communicates with a Bruel&Kjaer 2034 double channel FFT
spectrum analyzer to perform 1/3 of octave analysis of an input signal
The 2034 acquires 801 points for each FFT spectrum, so to cover the
whole audio range, the spectrum should be acquired twice. The first
time, this is done in a band from 0 Hz to 800 Hz and the second time
the higher frequency limit is increased to 25.6 kHz.
The measurement is done by considering that a Power Spectral Density is
acquired by the instrument. This means that the signal acquired has its
power spectral density which is larger of the FFT bands of the instrument.
In other words, this works correctly when using a pink or white noise,
but not a signal having a line spectrum.

The output can be written on the screen of the PC running this utility,
or can be plotted in a graphical way on the screen of the BK 2034 itself.
It is also possible to choose a file where to write the results.

The following options are available:

|--------|------------------------------------------------------------|
|  -h    | Show this help
|--------|------------------------------------------------------------|
|  -b    | Change the board interface index (GPIB0=0,GPIB1=1,etc.)
|--------|------------------------------------------------------------|
|  -p    | Change the primary address of the BK 2034.
|--------|------------------------------------------------------------|
|  -s    | Change the secondary address of the BK 2034.
|--------|------------------------------------------------------------|
|  -cb   | Acquire ch.B instead of ch.A.
|--------|------------------------------------------------------------|
|   -h1  | Acquire H1 transfer function instead of the spectrum of ch.A.
|        | In this case, the transfer function will be normalized to the
|        | Of each octave: a flat H1 transfer function will give a flat
|        | third of octave representation.
|--------|------------------------------------------------------------|
|   -h2  | Acquire H2 transfer function instead of the spectrum of ch.A.
|        | See -h1 for the representation.
|--------|------------------------------------------------------------|
|   -a   | Choose the number of averages to be done on each acquisition.
|        | The default value is 20.
|--------|------------------------------------------------------------|
|  -l    | Perform only the low frequency acquisition (the higher band 
|        | therefore will be the 1/3 of octave comprised between
|        | 562 Hz and 708 Hz.
|--------|------------------------------------------------------------|
|  -f    | Perform only the high frequency acquisition (the lowest band
|        | will start from 447 Hz).
|--------|------------------------------------------------------------|
|   -o   | Write on a file the results.
|--------|------------------------------------------------------------|
|   -lf  | Write on a file the data collected in the first pass.
|--------|------------------------------------------------------------|
|  -ff   | Write on a file the data collected in the second pass.
|--------|------------------------------------------------------------|
|  -n    | Do not draw the graph on the BK2034 at the end of acquisitions.
|--------|------------------------------------------------------------|
|  -v    | Specify vertical range in dB for the graphs (between 5 and 160).
|--------|------------------------------------------------------------|
|  -c    | Use a calibration file. Measurement results will be normalized
|        | to those read from the given file.
|--------|------------------------------------------------------------|
