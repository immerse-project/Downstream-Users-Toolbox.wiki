# Introduction and description
Brief introduction to the Assessment/Analysis case

# Installation
Scripts to install your run-time environment

e.g. if using python with conda:

If needed install miniconda

````
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
sh Miniconda3-latest-Linux-x86_64.sh
````

Install your dependencies to a conda environment
eg
````
conda config --add channels conda-forge #add channels is needed
conda create -n=py38 python=3.8 numpy>=1.22.3 matplotlib>=3.5.1 etc... # create an environment
source activate  py38                   # activate new environment
````

# Gather example data

Make a directory
````
mkdir my_example_data
cd my_example_data
````
Get the data
````
wget https://where-my-data-is.com/my-data
````
# Clone the IMMERSE WP8 repository

Make a directory
````
mkdir my_toolbox_code
cd my_toolbox_code
````
get the code
````
git clone git@github.com:immerse-project/Downstream-Users-Toolbox.git

cd Downstream-Users-Toolbox<case-Study-name>
````

# Start you jupyter notebook client
e.g. in a web-broswer
 https://jupyterhub-wekeo.apps.eumetsat.dpi.wekeo.eu/

# Load and run the example

# Sample output

Provide some nice figures here







