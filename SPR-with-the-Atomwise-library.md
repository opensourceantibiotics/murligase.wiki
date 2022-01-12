@LauraDS1 has carried out several SPR experiments with the Atomwise library. 

Control experiments were done to determine AMPPCP KD with PaMurC, D, and E. (AMPPCP is a non-hydrolyzable, stable ATP analogue). The experiments to determine the KD values for AMPPCP showed 2 binding events for PaMurD. The first event presents positive binding signal and a KD1 of 1.5 uM, while the second event showed a negative binding signal and KD2 of 290 uM. In the case of PaMurE and PaMurC, only one event was detected.

![](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/SPR_controls.png)

The Atomwise library was screened at a single concentration of 500 uM against PaMurC, PaMurD, and PaMurE. Some compounds binding signal would be due to non-specific binding (NSB) or multiple binding sites which could also be considered NSB. Negative binding signal usually corresponds to larger conformational changes. 

The dose response experiments to determine KD were carried out against all three enzymes using 500uM as the top concentration, and ten ½ serial dilutions were performed per compound. 

Additionally, a screen was performed in the presence of AMPPCP (1mM) against all three enzymes. The experiments were carried out using a dual injection method: 

• Injection 1: running buffer + 1 mM AMPPCP 

• Injection 2: running buffer + 1 mM AMPPCP + 500 uM compound 

The binding values cannot be compared to the first screen. Laura has inspected all binding curves and determined that she is not fully confident about the presence of binding for anything with a binding signal lower than about 15 RU. 

![](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/Atomwise_SPR.png)

*Please note, the KD values for the AW compounds might not be accurate due to the compound solubility under these conditions and the potential presence of NSB. Some dose response graphs will show sigmoidal curves which could be an indication of both 2 binding sites or NSB interference.

XChem hits that showed binding in the presence of AMPPCP are of interest as potential allosteric inhibitors. The [XChem results](https://github.com/opensourceantibiotics/murligase/wiki/XChem-EcMurE-Atomwise-library-1) showed binding in a possible allosteric pocket. Compound binding here is not expected to compete with ATP.

Compounds that showed a negative binding signal in the absence of AMPPCPC and no binding in the presence of AMPPCP are of interest as potential ATP competitors. ATP also shows a negative binding signal, which is consistent with the large conformational change that occurs when ATP binds the mur ligases.

![](https://github.com/opensourceantibiotics/murligase/blob/master/WikiFiles/Atomwise_SPR_compounds.png)

Follow up experiments to calculate KD values would need a significant amount of AMPPCP and it was not feasible at the time the experiments took place. Laura suggests that the entire library should be tested on the enzymatic assay and compare the results to this SPR experiments in order to: 

• determine if there is a correlation between the enzymatic assay results and the SPR, 

• understand better how to interpret SPR data for future experiments, 

• determine if negative binding means there exists binding at the ATP site, 

• determine if the XChem hits present inhibit activity.

Explained experiments and results can be downloaded here:
<https://github.com/opensourceantibiotics/murligase/blob/2c917caa9c4b1c15bb0c77151b995c8fd3801ddd/docs/SPR_results_Nov2021.pdf>

The screening and dose response results summary can be found here:
<https://github.com/opensourceantibiotics/murligase/blob/2c917caa9c4b1c15bb0c77151b995c8fd3801ddd/docs/SPR_Mur_AW_results.xlsx>

And the dose response graphs here:
<https://github.com/opensourceantibiotics/murligase/blob/2c917caa9c4b1c15bb0c77151b995c8fd3801ddd/docs/SPR_Mur_AW_GraphsKD.pdf>

Relevant discussion may be found at Issues [#55](https://github.com/opensourceantibiotics/murligase/issues/55) and [#61](https://github.com/opensourceantibiotics/murligase/issues/61)
