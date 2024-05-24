![Screenshot 2024-05-24 at 21 46 10](https://github.com/opensourceantibiotics/murligase/assets/58538740/35cfa6d8-e785-4397-8a26-9dab846b0533)


OSA Series 1 project was focused on structural modifications of a potent MurC inhibitor AZ5595, developed by AstraZeneca through a lead modification campaign. Despite having single digit nanomolar activities against Eco and Pae MurC, it suffered from permeability issues and bacterial efflux mechanisms, and thereby failed to translate such potency to antibacterial activity against wild-types.

[Ref1] https://pubs.acs.org/doi/10.1021/cb500360c

![](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/GA_ACSChemBiol_2014_2274-2282.PNG)

Image from: Graphical abstract of the [2014 AZ paper]( http://doi.org/10.1021/cb500360c). Compound **10** is the lead **AZ5595**.


Initially, we brought in the eNRTy rules from Hergenrother’s team: replacing the alcohol group in AZ5595 (and other potent derivatives) with amine, guanidinium or pyridinium groups as well as introducing strengthened rigidity (less rotational bonds) in pursuit of a better accumulation in bacteria.

[Ref 2] https://www.nature.com/articles/nature22308

[Ref 3] https://pubs.acs.org/doi/full/10.1021/acsinfecdis.0c00715



Additionally, considering Mur ligases share a highly conserved active site across enzyme types and bacterial species (also proven by [latest crystallography data](https://github.com/opensourceantibiotics/murligase/wiki/PDB-and-Fragalysis), see the following overlaying figures), further multi-targeting modifications (bioisostere replacement, ligand growing, and scaffold hopping) were implemented in hope of obtaining better binding interactions (especially targeting the active site helix which originally binds the ADP phosphate group) and improved binding pocket compatibility (reduce the potential steric clashes with Mur ligase C-terminus).

[Ref 4] https://onlinelibrary.wiley.com/doi/full/10.1111/mmi.12758

![Screenshot 2024-05-24 at 21 56 58](https://github.com/opensourceantibiotics/murligase/assets/58538740/b37f132e-2eda-4819-9e23-e8146490deff)

Consistency in key interactions between AZ5595 and its derivatives with Mur ligase ATP binding site residue ASN. (a) Overlay of different Mur ligase crystal structures of different species (Pae MurC 8DOF (yellow), 6X9F (pink), 6X9N (blue), Pae MurD 7U35 (white), Eco MurD 3UAG (green), Eco MurE 7B53 (magenta) with AZ inhibitors (OSA_001044, AZ8074, AZ5595) in the ATP binding pocket, among which the residue ASN remains conserved in its binding position across different Mur ligases from different origins. (b) 2D illustration of the consistency of the binding mode.


![Screenshot 2024-05-24 at 21 58 09](https://github.com/opensourceantibiotics/murligase/assets/58538740/57ddedc4-6642-4fb4-a9f6-58bf0f46716a)

Structural overlay of ATP binding site from different Murs and 2D illustration of their binding mode with ADP. (a) Overlay of A. baumannii, E. coli, and P. aeruginosa MurC–F ligase crystal structures with ADP bound. The target helices are indicated by the yellow box. (b) A 2D illustration of the Pae MurD ADP binding mode (PDBID 7U35).




@Yuhang-CADD's progress in the following routes for synthesizing **AZ leads** and further pyrazolopyrimidine analogues:
![Progress on AZ lead modifications](https://user-images.githubusercontent.com/58538740/206048276-e104fdd1-ea2e-46e4-9e32-9eb785700343.png)


Ongoing discussion may be found primarily at Issues [#31](https://github.com/opensourceantibiotics/murligase/issues/31), [#35](https://github.com/opensourceantibiotics/murligase/issues/35), [#36](https://github.com/opensourceantibiotics/murligase/issues/36), [#38](https://github.com/opensourceantibiotics/murligase/issues/38), [#46](https://github.com/opensourceantibiotics/murligase/issues/46), [#64](https://github.com/opensourceantibiotics/murligase/issues/64), [#65](https://github.com/opensourceantibiotics/murligase/issues/65), [#86](https://github.com/opensourceantibiotics/murligase/issues/86), [#88](https://github.com/opensourceantibiotics/murligase/issues/88), [#90](https://github.com/opensourceantibiotics/murligase/issues/90)as well as in [project meetings](https://github.com/opensourceantibiotics/murligase/wiki/Project-Meetings).
