# Postprocessing with R

`Rscript printXS.R FinalEvents.dat`

`Rscript convertToCSV.R FinalEvents.dat`

# Postprocessing with python

`python3 pidecay.py input.csv output.csv`

# Converting to HepMC
This requires an installation of hepmc2 and an installation of Eigen3 and boost.

`g++ -std=c++17 -O2 -DNDEBUG -o toHepMC -I/HEPMC2LOCATION/include -I/usr/include/eigen3  -L/HEPMC2LOCATION/lib -lHepMC toHepMC.cxx`

`./toHepMC -c inputfile.csv -o outputfile.hepmc2g`