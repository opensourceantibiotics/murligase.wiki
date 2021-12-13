# Computational Chemistry Tools

[RSC CICAG](http://www.rsccicag.org) has hosted a number of workshops for key Open-Source chem software, these workshops are now all available on YouTube.

DataWarrior https://youtu.be/Is2hLqqSFvM <br>
PyMOL https://youtu.be/qOxS2wqajdg <br>
GoogleCoLab https://youtu.be/KEIpJ50Jc0w <br>
ChEMBL https://youtu.be/zpzJutFTtL4 <br>
Fragalysis https://youtu.be/LVWd50CgU4g <br>
Knime https://youtu.be/lP0Yh6kKNsA <br>

Whilst there are also number of Open Source computational toolkits and command-line tools they often present a step learning curve for new users. (An introduction to another tool, SeeSAR, [was offered to the OSA team](https://github.com/opensourceantibiotics/murligase/issues/59), and can be re-activated) In an effort to provide a simpler environment to access these tools this page will highlight a series of Jupyter notebooks that users can use to run key computational studies that might be undertaken in a drug discovery project.

To use these notebooks you will need to have Jupyter and a number of Python libraries installed. The easiest way to do this is to use Anaconda. Anaconda is a modern package manager and seems to be becoming the preferred source of scientific software. 

Everyone is welcome to contribute Jupyter notebooks, I'd certainly recommend reading "Ten simple rules for writing and sharing computational analyses in Jupyter Notebook" [DOI](https://doi.org/10.1371/journal.pcbi.1007007) which gives some great tips.
> Whether you use notebooks to track preliminary analyses, to present polished results to collaborators, as finely tuned pipelines for recurring analyses, or for all of the above, following this advice will help you write and share analyses that are easier to read, run, and explore.

To run these tools you will need a little familiarity with using the command-line interface. On a Mac this is the Terminal app found in the Utilities folder in the Applications folder. If you want a quick introduction to the UNIX command line try [Learn UNIX in 10 minutes](https://networking.ringofsaturn.com/Unix/learnUNIXin10minutes.php)

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/terminal.png)

Install Conda using the instructions here [https://www.anaconda.com/distribution/](https://www.anaconda.com/distribution/)

The following installs a variety of useful packages (you will not need all), if you only want to install those essential for running the Jupyter notebook I've added a .yml file in the folder that you download containing the notebook below. You can use this to only install the essential packages. First add another search channel conda-forge (https://conda-forge.org) which has much of the scientific software.

Then in a terminal window type

	conda config --add channels conda-forge
	conda install jupyter
	conda install -c rdkit rdkit
	conda install numpy
	conda install scipy
	conda install scikit-learn
	conda install pandas
	conda install matplotlib
	conda install seaborn
	conda install openbabel
	conda install py3dmol

You should now have all the components installed to run Jupyter notebook. To run a notebook you need to use the Terminal to navigate to the folder containing the notebook, use the unix command [cd](https://en.wikipedia.org/wiki/Cd_(command)) (change directory) followed by the path to the folder.

	cd /Users/username/Projects/OpenSourceAntibiotics/UsingSmina

If you then type [ls](https://en.wikipedia.org/wiki/Ls) (List) you should a listing of all files within the folder.

	ls
	373ligand_only.pdb			protein_minus_ligand.pdb
	ConformationGenerationDocking.ipynb	protein_plus_373ligand.pdb
	asinexSelection.sdf			environment.yml

To start the Jupyter kernel in the Terminal type

	Jupyter notebook

You should see the jupyter server start up in the Terminal and your web browser open showing the list of files in the folder. 

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/jupyter.png)

Now click on the link ConformationGenerationDocking.ipynb

This will open the notebook, you should now be able to step through the cells in the notebook by clicking the run arrow in the notebook menu bar.

![notebook](https://opensourceantibiotics.github.io/murligase/CompChemTools/notebook.png)

### Installing smina

SMINA (https://sourceforge.net/projects/smina/) is a command-line application for docking. Instructions for installation are on the website. By default it will be installed in 

	/usr/local/bin/smina.osx

After you have installed smina you need to give it permission to execute using the Terminal command

	chmod +x /usr/local/bin/smina.osx

You can then check it is all working by typing in the Terminal

	/usr/local/bin/smina.osx --help

and you should see the Smina help.


***


## Datawarrior chemically intelligent spreadsheet

DataWarrior is a free application for visualisation, filtering and analysis of chemical datasets. Most of DataWarrior's functionality is described in detail in its user manual. DataWarrior installers for Linux, Macintosh and Windows can be downloaded from the [download page](http://www.openmolecules.org/datawarrior/download.html). There is a [demo workflow here](https://github.com/opensourceantibiotics/murligase/wiki/Selecting-compounds-for-docking) that gives you an idea how you might go about selecting/filtering a compound dataset prior to running a docking exercise. 

![notebook](https://opensourceantibiotics.github.io/murligase/CompChemTools/DataWarrior.png)

There is a video describing it's use here [https://youtu.be/ReaPf9xmTR8](https://youtu.be/ReaPf9xmTR8)


***

## Getting Protein minus ligand files from PyMOL

* Select ligand, from “Action menu” select “extract object”
* This will extract the ligand and create a separate object
* The protein and ligand can then be Exported independently

There is a video demonstrating this here [https://www.youtube.com/embed/enr06ZVKgDY](https://www.youtube.com/embed/enr06ZVKgDY).

***
## Generating 3D chemical structures

There are a number of desktop drawing packages that will allow the user to create 2D chemical structures, these are fine for use in reports, schemes etc. but any modelling will need to be done on a 3D structure. In addition it is possible to download datasets of structures in SMILES format.

There are several options for generating 3D structures from 1D (SMILES) or 2D (mol, sdf, cdx etc.) starting points, both desktop tools and online resources. This page has more [details of the various options](https://github.com/opensourceantibiotics/murligase/wiki/Generating-3D-Structures).

***

## A Jupyter Notebook to aid Docking to MurD protein
This notebook implements a typical protocol for docking ligands to a target protein. It uses RDKit (http://www.rdkit.org) to generate a number of reasonable conformations for each ligand and then uses SMINA (https://sourceforge.net/projects/smina/) to do the docking. Two methods of docking are implemented, the first docks into a rigid receptor, the second sets the protein side-chains around the active site to be flexible. Bear in mind flexible docking will be much, much slower. In the optional final step the resulting docked poses are rescored using a random forest model described in this publication [DOI](https://doi.org/10.1038/srep46710). You can read more details of the [notebook here](https://opensourceantibiotics.github.io/murligase/CompChemTools/ConformationGenerationDocking.html) and you can download a folder containing the notebook and the [necessary files here](https://opensourceantibiotics.github.io/murligase/CompChemTools/UsingSmina.zip).

This folder contains a .ylm file that can be used to install all the packages needed to run the notebook.

cd to the folder containing the notebook and .yml file then type the following in the terminal (replacing myprojectname with something more memorable)

	conda env create -n myprojectname -f environment.yml

This creates an environment containing the packages to run the notebook. Now type the following

	conda activate myprojectname
	jupyter notebook

The notebook is ready, with links to the demo files.
There is now a video showing this process here [https://youtu.be/xk8Ny8eDlfU](https://youtu.be/xk8Ny8eDlfU).

You can type “conda env list” to see all the projects you have created.

***


## A Jupyter Notebook to select and visualise molecules from the docking notebook (experimental).
Having run the docking experiment the next task is to select molecules for purchase/testing, while you could simply select the top 10% scoring structures it is always worth having a look at the docked structures to see if any have bad conformations or contain reactive functional groups. This notebook aims to help with the sorting and selecting.

To do this we need a couple of other tools these can be installed by typing the following commands into the Terminal.

	pip install py3Dmol
	conda install openbabel
	conda install -c schrodinger pymol

py3Dmol allows display of 3D structures in the Jupyter notebook, openbabel is a cheminformatics library and pymol is a molecular viewer for both biomolecules and small molecules.

As before this folder contains a .ylm file that can be used to install all the packages needed to run the notebook.

cd to the folder containing the notebook and .yml file then type the following in the terminal (replacing myprojectname with something more memorable)

	conda env create -n myprojectname -f environment.yml

This creates an environment containing the packages to run the notebook. Now type the following

	conda activate myprojectname
	jupyter notebook

The notebook is ready, with links to the demo files.

The notebook uses the result of the Docking/Scoring notebook (Alldata.sdf.gz) as input and the protein that was used for the docking (protein_minus_ligand.pdb). As it is written it assumes these two files are in the same folder as the notebook.

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/DockingSelection.png)

A key feature of this notebook is the use of Pymol as the external molecule viewer, we need to start it in manner that will allow remote commands. In the Terminal type

`pymol -R`

The start up text should include

`xml-rpc server running on host localhost, port 9123`

We can now send commands to Pymol using this port.

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/PymolStart.png)

You can read more about the [notebook here](https://opensourceantibiotics.github.io/murligase/CompChemTools/ViewingDockingResultsTest/ViewingDockingResultsTest.html) and download the notebook and the [necessary files here](https://opensourceantibiotics.github.io/murligase/CompChemTools/Visualisation.zip).

Key section on sending commands to Pymol is shown below, the full [list of available command is here]( https://pymol.org/pymol-command-ref.html).

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/pymolCommands.png)

If you have selected more than one molecule from the docking you should be able to browse through them using the buttons highlighted in red in the bottom write corner of the Pymol window.

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/pymolscreenshot.png)


***


## A Jupyter Notebook to interact with the IBM RXN API

[IBM RXN](https://rxn.res.ibm.com) is a free web service for predicting reactions and retrosynthesis described in a couple of publications, [reaction prediction](https://t.co/HSF7MEtJ28?amp=1) and [the multi-step retrosynthesis algorithm](https://t.co/keXMAcN7H2?amp=1).

> Similar to other work, we treat reaction prediction as a machine translation problem between SMILES strings of reactants-reagents and the products. We show that a multi-head attention Molecular Trans-former model outperforms all algorithms in the literature, achieving a top-1 accuracy above 90% on a common benchmark dataset. Our algorithm requires no handcrafted rules, and accurately predicts subtle chemical transformations. Crucially, our model can accurately estimate its own uncertainty, with an uncertainty score that is 89% ac-curate in terms of classifying whether a prediction is correct. Furthermore, we show that the model is able to handle inputs without reactant-reagent split and including stereochemistry, which makes our method universally applicable

It can be accessed via a web interface at https://rxn.res.ibm.com/rxn/sign-in and it also has a documented API which was updated recently. A python wrapper for the IBM RXN api has been published and it was available on GitHub. https://github.com/rxn4chemistry/rxn4chemistry

To install use PIP

`pip install rxn4chemistry`

You then need to register and get an api key here https://rxn.res.ibm.com/rxn/user/profile.

If you have used the Jupyter notebooks above you have probably installed all the python libraries needed.

The website gives instructions on how to access the various api elements, the following Jupyter notebook uses the retrosynthesis option.

The first part of the script imports a set of selected structures from a docking run and displays the structures in a Pandas data frame.

`selected_df = PandasTools.LoadSDF(SelectedsdfFilePath,molColName='Molecule', removeHs=True)`

We then add a SMILES string we will use to send to the web service.

`selected_df['SMILES'] = selected_df.Molecule.apply(Chem.MolToSmiles)`

You can then choose the molecule you want to make, and submit the SMILES for retrosynthesis suggestions.

`response = rxn4chemistry_wrapper.predict_automatic_retrosynthesis(product=theSMILES)`

`# rerun this until the status is 'SUCCESS', keep in mind the server allows only 5 requests per minute`
`# and a timeout between consecutive requests of 2 seconds`
`#If it times out, wait a couple of minutes and rerun.`

`import time`

`while True:
        results = rxn4chemistry_wrapper.get_predict_automatic_retrosynthesis_results(response['prediction_id'])
        if results['status'] == 'SUCCESS':
                break
    time.sleep(30) #check every 30 secs`

There are limits to how often you can poll the server so we need to include a delay. Once it has completed we can get the results

![terminal](https://opensourceantibiotics.github.io/murligase/CompChemTools/0-0.png)

You can read more details of the [notebook here](https://opensourceantibiotics.github.io/murligase/CompChemTools/retrosynthesis.html)  and you can [download the notebook and a demo input file here](https://opensourceantibiotics.github.io/murligase/CompChemTools/IBMRXN.zip).


***


## A Jupyter Notebook to access structures and data from the master worksheet
This notebook demonstrates how to get the structures and data from the master worksheet, then convert the SMILES to molecule objects using RDKit that allow some simple manipulations and visualisations. SMILES (Simplified Molecular Input Line Entry System) is a line notation (a typographical method using printable characters) for entering and representing molecules and reactions. https://www.daylight.com/dayhtml/doc/theory/theory.smiles.html
You can read more details of the [notebook here](https://opensourceantibiotics.github.io/murligase/CompChemTools/OpenSourceAntibioticsGetMolecules.html) and you can [download the notebook here](https://opensourceantibiotics.github.io/murligase/CompChemTools/OpenSourceAntibioticsGetMolecules.ipynb.zip).


## All Open Source Antibiotics structures

https://opensourceantibiotics.github.io/murligase/CompChemTools/ForIndexing/OSA_data.html