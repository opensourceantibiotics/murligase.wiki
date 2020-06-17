There are a number of desktop drawing packages that will allow the user to create 2D chemical structures, these are fine for use in reports, schemes etc. but any modelling will need to be done on a 3D structure. In addition it is possible to download datasets of structures in [SMILES format](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system).

There are several options for generating 3D structures from 1D (SMILES) or 2D (mol, sdf, cdx etc.) starting points, both desktop tools and online resources. Whilst there are a number of different file types that can store 3D chemical structures the sdf file format is probably the most useful. Multiple compounds are delimited by lines consisting of four dollar signs ($$$$). A feature of the SDF format is its ability to include associated data.

There is a comprehensive list of tools for [3D structure generation here](http://www.vls3d.com/links/chemoinformatics/3d-structure-generator). 

### Using OpenBabel

[OpenBabel](http://openbabel.org/wiki/Main_Page) is an open-source cheminformatics toolkit, it can be used from the command-line or using a GUI [iBabel for Macs](https://www.macinchem.org/ibabel/version4/iBabel4_0.php) and a [Windows GUI](http://openbabel.org/wiki/Windows_GUI).

From the command-line 

`obabel –isdf  '/path_to_file/2Dstructures.sdf' -osdf   -O '/ path_to_file/3Dstructures.sdf' --gen3d `


where -isdf defines the input file type and -osdf the output file type. OpenBabel can import a wide variety of file formats including sdf, mol, xyz, smiles.

Full details of the [OpenBabel commands can be found here](https://open-babel.readthedocs.io/en/latest/index.html)

The same command can be elicited from iBabel as shown below.

![iBable3D](https://opensourceantibiotics.github.io/murligase/CompChemTools/iBabel3D.png)

### Using DataWarrior

[DataWarrior](http://www.openmolecules.org/datawarrior/download.html) is a free application for visualisation, filtering and analysis of chemical datasets. After loading the file containing the 2D structures you can generate a file containing 3D structures by selecting the "Generate Conformers" menu item and then setting the Max Conformer count to 1 and selecting the "Write to file" option as shown below.

![Datawarrior3D](https://opensourceantibiotics.github.io/murligase/CompChemTools/Datawarrior3D.png)


The 2D and 3D files can then be compare in the Viewer in iBabel.

![compare2D3D](https://opensourceantibiotics.github.io/murligase/CompChemTools/compare2D3D.png)

