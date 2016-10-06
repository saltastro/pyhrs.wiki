These installation instructions are for installing pyhrs with Anaconda. They assume you are starting on new installation. 

     #set up the virtual environment
     conda create --name pyhrs python=2.7
     source activate pyhrs 
   
     #install conda packages
     conda install astropy scipy matplotlib pyqt==4 
     conda install -c astropy ccdproc specutils
  
     # install pip packages
     pip install pyspectrograph 

     #download development version of pyhrs
     git clone https://github.com/saltastro/pyhrs.git
     cd pyhrs
     python setup.py develop
     cd ..

     #If you will be re-identifying orders, then download specreduce as weel
     git clone https://github.com/crawfordsm/specreduce.git
     cd specreduce
     python setup.py develop
     cd ..