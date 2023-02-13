**Background**: Mur ligases as targets for new antibiotics ([DOI](https://openlabnotebooks.org/mur-ligases-as-targets-for-new-antibiotics/))

## Chemistry of Enzymes

* **MurC ligase** or UDP-N-acetylmuramoyl-L-alanine ligase adds L-alanine (**L-Ala**) to the UDP precursor---UDP-MurNAc (**UNAM**) and generates UDP-N-acetylmuramoyl-L-alanine (**UMA**).

* **MurD ligase** or UDP-N-acetylmuramoyl-L-alanine:D-glutamate ligase catalyzes the conversion of **UMA**, D-glutamate (**D-Glu**) and ATP to UDP-N-acetylmuramoyl-L-alanine-D-glutamate and ADP, giving UDP-MurNAc-L-Ala-D-Glu (**UMAG**).

* **MurE ligase** or UDP-N-acetylmuramoyl-L-alaninyl-D-glutamate-2,6-diaminopimelate ligase adds meso-diaminpimelate (**mA2pm**) to UMAG and forms UDP-MurNAc-L-Ala-D-Glu-mA2pm, also known as UDP-N-acetylmuramoyl:tripeptide (**UMT**).

* **MurF ligase** or UDP-N-acetylmuramoyl-L-alanine-D-glutamyl-lysine-D-alanyl-D-alanine ligase adds D-alanyl-D-alanine (**D-Ala-D-Ala**) to peptidoglycan stems and achieves UDP-MurNAc-L-Ala-D-Glu-mA2pm/L-Lys-D-Ala-D-Ala, also known as UDP-N-acetylmuramoyl:pentapeptide (**UMPP**).

![Screenshot 2022-04-19 at 16 47 29](https://user-images.githubusercontent.com/91056178/164043759-2478ecc0-38d5-4bc2-b583-115041b80603.png)


## Structure and Mechanism of Enzymes

The enzyme mechanism has been studied ([DOI](http://dx.doi.org/10.1006/jmbi.1999.2800)) and multiple crystal structures published. The image below shows PDB code [3uag](https://www.rcsb.org/structure/3uag) highlighting the position of ADP (coloured blue) and UDP-N-acetylmuramoyl-L-alanine (UMA coloured green) for MurD _Escherichia coli_ (strain K12).


![substrateBound](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/substratebinding.png)

You can view and rotate the [3D structure of the enzyme here](https://opensourceantibiotics.github.io/murligase/3uag.html). All four enzymes are topologically similar. 

## Literature Inhibitors

* There is a recent review of known inhibitors [Mur Ligase Inhibitors as Anti-bacterials: A Comprehensive Review](https://doi.org/10.2174/1381612823666170214115048) and [another from Gobec et al in 2014](https://www.sciencedirect.com/science/article/abs/pii/S0045206814000224).

* Novel pyrazolopyrimidine-based inhibitors of _Pseudomonas aeruginosa_ MurC  have been reported [CHEMBL3355659](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL3355659) derived from a high-throughput screening hit [DOI](http://dx.doi.org/10.1021/cb500360c). 

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL3355659.png" alt="CHEMBL3355659" width="200"/>

Radio-labeled precursor incorporation showed these compounds selectively inhibited peptidoglycan biosynthesis, and genetic studies confirmed the target of pyrazolopyrimidines to be MurC. **CHEMBL3355659** was a potent enzyme inhibitor (IC50 0.001 uM), but showed poor activity against wild-type bacteria. However, it showed appreciable antibacterial activity against efflux-deficient mutants, strongly suggesting the low antibacterial potency arose from an efflux problem (also examined in a separate publication ([DOI](http://dx.doi.org/10.1128/AAC.02890-14)).

* A series of phosphorylated hydroxyethylamines have been evaluated for inhibitory activity against Mur ligases. The most potent inhibitor [CHEMBL473552](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL473552) had an IC50 of 6 μM on MurE.

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL473552.png" alt="CHEMBL473552" width="250"/> <br>

* A series of hydroxy-substituted 5-benzylethazolidine-4- compounds were synthesized and tested as inhibitors of Mur ligase. ([DOI](https://chemistry-europe.onlinelibrary.wiley.com/doi/10.1002/cmdc.200900449)) [CHEMBL2170127](https://www.ebi.ac.uk/chembl/compound_report_card/CHEMBL2170127/) has the strongest inhibitory activity on MurD-F, with an IC50 value between 2 and 6 μm.

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL2170127.png" alt="CHEMBL562422" width="400"/>

* A virtual screening campaign combining three-dimensional structure-based pharmacophores and molecular docking calculations ([DOI](https://doi.org/10.1016/j.bmcl.2009.03.141)) identified benzene 1,3-dicarboxylic acid derivatives shown to possess dual MurD and MurE inhibitory activity, [CHEMBL562422](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL562422) and [CHEMBL564223](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL564223).

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL562422.png" alt="CHEMBL562422" width="550"/>

This work has been continued ([DOI](https://doi.org/10.1016/j.bmc.2014.05.058)) to improve activity against all _Escherichia coli_ MurC–MurF enzymes to afford [CHEMBL3310464](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL3310464). Steady-state kinetics studies suggested this class to act as competitive inhibitors of the MurD enzyme towards d-Glu.

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL3310464.png" alt="CHEMBL3310464" width="500"/> <br>

Steady-state kinetics studies from sequential work ([DOI](https://link.springer.com/article/10.1007/s10822-015-9843-6)) suggested [CHEMBL564223](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL564223) acts as an ATP competitive inhibitor against MurD enzyme. Furan-based benzene mono- and dicarboxylic acid derivatives, like [PubChem2287101](https://pubchem.ncbi.nlm.nih.gov/compound/2287101) possessed promising multiply inhibition activity against S. aureus Mur ligases.

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/PubChem2287101.png" alt="PubChem2287101" width="450"/> <br>


* Dual inhibitors of MurD and MurE Ligases have been reported [DOI](https://dx.doi.org/10.1021%2Fml300047h) with activities against _Escherichia coli_ and _Staphylococcus aureus_ (IC50 values between 6.4 and 180 μM). An example being [CHEMBL2151317](https://www.ebi.ac.uk/chembl/compound/inspect/CHEMBL2151317).


<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL2151317.png" alt="CHEMBL2151317" width="300"/> <br>


* The activities of known inhibitors of  _Escherichia coli_ MurD have been evaluated against the MurD enzymes from _Staphylococcus aureus_, _Streptococcus pneumoniae_, **Borrelia burgdorferi** and _Mycobacterium tuberculosis_ ([DOI](https://doi.org/10.1016/j.bcp.2012.06.006)). Many of the _E. coli_ MurD inhibitors were less potent against the other four species. Examination of the sequences suggests that Leu416 in _E. Coli_ but Phe or Trp in other species may be responsible for the differences in activity observed. 

<img src="https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/Leu416.png" alt="otherspecies" width="500"/> <br>


* Two small molecule inhibitors of _Streptococcus pneumonia_ MurF have been identified by NMR screening ([DOI](https://doi.org/10.1110/ps.051604805)) CHEMBL327236 and CHEMBL329363.

<img src="https://github.com/opensourceantibiotics/MurLigase/blob/master/WikiFiles/CHEMBL329363.png" alt="CHEMBL329363" width="550"/>

The X-ray structures were subsequently determined [2AM1](http://www.rcsb.org/structure/2AM1) and [2AM2](http://www.rcsb.org/structure/2AM2).  The uridine–ribose binding site overlaps with the corresponding ligand binding site observed for these two compounds.

* In general the majority of MurD inhibitors reported to date fail to show robust antibacterial activity, with poor cell penetration thought to be a common issue.

* For many of these inhibitors the crystal structures have been [determined](http://www.rcsb.org/pdb/results/results.do?tabtoshow=Current&qrid=4C40CDCA), and a selection are shown overlaid below (inhibitors coloured magenta). These inhibitors occupy the UMA binding site.

![substrateBound](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/knownInhibitors.png)