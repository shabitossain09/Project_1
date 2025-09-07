## Installation by create a python environment
python -m venv .venv

## activate the virtual environment
# For Windows (in Git Bash):
source .venv/Scripts/activate

## Create a requirements.txt file and add all the library names
## Install required packages
pip install -r requirements.txt
#or
pip install pandas numpy matplotlib seaborn plotly
pip install ipykernel openpyxl
pip install scipy

# create a ipynb file
mkdir scripts
cd scripts
touch 01_data_analysis.ipynb

