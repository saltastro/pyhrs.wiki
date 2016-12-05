Prior to using pyhrs, you will need to download several data files that can be downloaded here: http://pysalt.salt.ac.za/hrs/

And you will also need to clone this repository somewhere.    
git clone https://github.com/saltastro/pyhrs

Calibrations files close to the date of your observations can be downloaded from here:
https://hrscal.salt.ac.za/

From there, go into the directory with raw data and do the following steps.  

1. Go into directory with raw data
2. Make a symbolic link to the pyhrs scripts directory

        ln -s [pyhrs]/scripts scripts
    
   where [pyhrs] is the directory where you have cloned the repository. 

3. Reduce the data

        python scripts/process.py [raw file] [mr]/[bias file] --o [mr]/[order file] --f [mr]/[flat file]

        python scripts/process.py H201512050014.fits ~/Pipeline/hrs_data/mr/HBIAS.fits --o ~/Pipeline/hrs_data/mr/HORDER.fits --f ~/Pipeline/hrs_data/mr/HFLAT.fits
 
4.  Extract the wavelength calibration spectra

        python scripts/extract.py [process file] [mr]/[Order file] [mr] 
        python scripts/extract.py pH201512050014.fits ~/Pipeline/hrs_data/mr/HORDER.fits ~/Pipeline/hrs_data/mr/

4) This should produce a file p[raw file_name]_spec.fits that has order, wavelength, and flux in it. A single or multiple orders can be then plotted using the `plot_spectra_order.py` script.

        python scripts/plot_spectra_order.py pH201512050014_spec.fits 96
