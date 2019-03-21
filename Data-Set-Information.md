# Downloading the Data
The MIMIC3 dataset can be found [https://mimic.physionet.org/](here). In order to access it, you must take an online course. Details can be found on the link.

# Data Path in Hoffman
The data can be found on Hoffman clusters as well. Here are some common directories used so far.
Prepossessed files by Dat can be found in `/u/flashscratch/d/datduong/MIMIC3database`.
Prepossessed files by Minh can be found in `/u/flashscratch/m/minhle/MIMIC3database`.


# Soft Links
For my projects, I set up a lot of soft links with respect to the root directory of the project. For the code to work out of the box, you should set up similar soft links.
1. `mkdir -p data/MIMIC3database`
2. `data/MIMIC3database/raw` -> `/u/flashscratch/d/datduong/MIMIC3database`
3. `data/processed`