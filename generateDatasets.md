# Generate Datasets

## Create your own homebrew dataset
The datasets are just json files. For a detailed look into the file format, see [file format] (fileFormat)

## Generate the pathfinder prd dataset
First get a local copy of the prd page:

    wget -m --no-parent http://paizo.com/pathfinderRPG/prd/

Then run the importscript:

    importPathfinder.py /path/to/paizo.com pathfinder.json



