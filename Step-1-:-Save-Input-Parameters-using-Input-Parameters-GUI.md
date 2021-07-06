## Step 1 : Save Input Parameters using Input Parameters GUI

1. Open [runFiberPhotometryAnalysis.ipynb](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/runFiberPhotometryAnalysis.ipynb) in the Jupyter notebook and user will see instructions on it about how to open the Input Parameters GUI. Instructions to open Jupyter notebook is provided in [Installation Instructions](https://github.com/LernerLab/GuPPy#installation-instructions)

2. Instructions to open Input Parameters GUI is provided in the file [runFiberPhotometryAnalysis.ipynb](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/runFiberPhotometryAnalysis.ipynb)

3. When user opens Input Parameters GUI, select all the appropriate options required for their analysis and click on the save button. 

4. When user saves the Input Parameters, the location of the input parameters file will reflect as shown in the screenshot below.<br>

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Input_Parameters.png)

5. In the above screenshot, two folders which have TDT files for two different recording sessions are selected. User can select multiple folders or single**** folder for doing the analysis.

6. Input Parameters Options Explanation. <br>

* Combine Data? : Make this parameter **True** if user wants to combine the data, especially when there is two different data files for the same recording session.
* Eliminate first few seconds : It is the parameter to cut out first x seconds from the data. Default is 1 seconds.
* z_score and/or ΔF/F? (psth) : Parameter which decides what will be selected for PSTH computation. User can select z_score, ΔF/F or both. If user selects z_score, PSTH computation will be carried out using z_score trace.
* z_score and/or ΔF/F? (transients) : Parameter which decides what will be selected for transients detection. User can select z_score, ΔF/F or both. If user selects z_score, transients will be detected in z_score trace.
* z-score plot and/or ΔF/F plot? : Parameter which decides whether user wants to see the z-score and/or ΔF/F plot while carrying out the analysis.
* Moving Window for transients detection (int) : Transients in the z-score and/or ΔF/F are detected using this moving window. Default is 15 seconds. Change it based on the requirement.
* removeArtifacts? : Make this parameter **True** if there are artifacts and user wants to remove the artifacts. Initially, this parameter is always **False**. <br>
* Average Group? : Make this parameter **True** when user wants to do the average of multiple recording sessions.
* z-score or ΔF/F? (for visualization) : Whether user wants to use z-score or ΔF/F for the visualization of the results in the Visualization GUI.
* Visualize Average Results? : Make this parameter **True** when user wants to do the visualize the average analysis results.