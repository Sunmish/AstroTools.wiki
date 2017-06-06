`fluxtools.py` __will__ be a module to do common flux-measuring tasks with radio images. Including, but not limited to:

* `measure_forest`: simple source-finding and measuring, returning a catalogue of sources and properties,
* `measure_tree`: use `measure_forest` to return a catalogue and use `astropy` cross-matching to find source nearest to input coordinates. This is the intended use of this source-finding.
* `measure_aperture`: measure flux density within a circular aperture above given rms value/s,
* `measure_region`: measure flux density within polygon region specified by a DS9.reg file, a Kvis.ann file, or a list of polygon vertices, above given rms value/s? 
* estimate flux limits from rms maps? Possibly in the future!

Mostly ported from: [https://github.com/Sunmish/Witchwood](https://github.com/Sunmish/Witchwood), but improved!

***

# `measure_forest.py`

`measure_forest.py` is a command-line implementation of the `measure_forest` function. This allows running the function from outside of a `python` console (or equivalent). The standard help message below is displayed if one executes the task without specifying a FITS image:

    usage: measure_forest.py [options] FilePath.fits
    
    Calculate the flux densities of sources within a FITS file.
    
    positional arguments:
                       The FITS image. This can be a filepath to a FITS image or
                       an astropy.io.fits HDUList object.

    optional arguments:
      -h, --help       show this help message and exit
      -o , --outfile   File to write out results to. This creates a new file or
                       overwrites an exisiting one. Default is to not write out
                       results.
      -r , --rms       Either a single rms value for the input image, or an rms
                       image mirroring the input FITS image file.
      --cutoff1        The multiple of sigma required for detection of a source.
                       Default = 3 sigma.
      --cutoff2        The multiple of sigma required for growing a source
                       detection. Default = cutoff1 * sigma.
      --max_pix        Maximum number of pixels in a detection. This is useful to
                       set lower or higher depending on your image and whether
                       time is of concern. Default = 500.
      --min_pix        Minimum number of pixels required for a detection. Default
                       = 2.
      --diagonals      Specifies whether source detection concerns diagonally
                       connected pixels or not. Default = True.
      --LAS            Specifies whether or not to calculate the largest angular
                       scale of the detected sources. This can be slow. Default =
                       True.
      --annfile        File to write annotations to. This creates a new file or
                       overwrites and existing one. Default is to not create such
                       a file.
      --outimage       This allows writing out a FITS file with pixels not part of
                       detected sources set to NaN. Default is to not create such
                       a file.
      -v , --verbose   Print additional lines of output while running. Default =
                       False.

Using the function in a a `python` environment uses the same arguments when calling as a function, except one cannot use the shortform argument names (e.g. `v`).