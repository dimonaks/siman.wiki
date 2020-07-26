# For Windows Users
- Install [Anaconda](https://www.continuum.io/downloads).
- Run in command line *pip3 install siman*
# For Linux and Mac Users
- Run in command line *sudo pip3 install siman*
- If you want to use IPython Notebook you can install just [IPython](https://ipython.org/install.html) or [Jupyter Notebook](https://jupyter.readthedocs.io/en/latest/install.html)


# Additional packages 
for add_neb() and void search you may need to compile C++ file findpores.cpp with make_findpores in Siman folder

sudo pip3 install adjustText - required for fit_and_plot() extension


# Installation from source for experts
- Install python3 and numpy
- Download latest siman package from https://github.com/dimonaks/siman/archive/master.zip
    and unpack into your folder
- Inside the folder run sudo pip3 install . or just add path to package in your python project
- For full functionality install dependencies: matplotlib, [paramiko](http://www.paramiko.org/), [pymatgen](http://pymatgen.org/), [ase](https://wiki.fysik.dtu.dk/ase/), six, tabulate, pandas, scipy