a. In the individual analysis section of the GUI, navigate to the folder where your data is stored. The bar at the top indicates the current folder and any folders or files within that folder are displayed in the File Browser below. To navigate to a subfolder, click on the one you want to highlight it and then press the down arrow button to the right of the bar indicating the current folder. Once you are in the folder with your data, you can select a folder of data to analyze by moving it to the Selected Files column using the '>>' button. You can select one or more folders of data to analyze. To remove a folder from the selected files list, use the '<<' button. <br>

> **Note :**
> * The folder you select should have either TDT files, csv files or Neurophotometrics data files
> * If you are using csv files, there is a specific file structure you need to create. Please look at the [Sample data](https://northwestern.box.com/s/pmzpqey540gkftka669frax84ofk5f4h) to see the structure of these files. Make sure the column names of the csv files are as shown in the [Sample data](https://northwestern.box.com/s/pmzpqey540gkftka669frax84ofk5f4h), in lowercase. For each recording, you should have one csv file with your fiber photometry signal, one with your isosbestic control signal (if you're using it), and one or more with a list of behavioral timestamps for making PSTHs.


b. After identifying folders of data to analyze, there are a number of input paraments to specify based on what you would like to do. See below ('e') for an explanation of the different parameters you can set. Once you have selected your preferred options, save your Input Parameters file by clicking on the blue 'Save to file' button at the left hand side of the window. <br>

c. After clicking 'Save to file', the file location will be displayed in the 'Location to Input Parameters' box underneath the 'Save to file' button as shown in the screenshot below <br>

* If you change any options throughout the analysis, click the 'Save' button again to update the Input Parameters <br>
_Note: removeArtifacts should be set to 'False' initially until you determine if there are artifacts requiring removal_

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Input_Parameters_Individual.png)

d. As shown in the screenshot, multiple recording sessions can be analyzed simultaneously if desired <br>
_Note: selecting too many files at once may slow down processing speed_

e. Input Parameters Options Explanation: <br>

**Under Individual Analysis:**

* _Combine Data?_ : Make this parameter **True** if you want to combine multiple files, for example when a recording was stopped and restarted mid-session.

* _Isosbestic Control Channel?_ : Make this parameter **True** if you want to use an isosbestic control channel in your analysis. Make this parameter **False** if you do not want to use or don't have a control channel.

* _Eliminate first few seconds_ : This parameter eliminates the first x seconds from the data. Default is 1 second.

* _Window for Moving Average filter (int)_ : GuPPy filters your data using a zero-phase moving average linear digital filter. You can adjust the window over which the moving filter is calculated. The default is 100 data points, and we suggest leaving this setting at the default unless you have a identified a specific need to change it.<br>

> **Note :**<br>
          - If the sampling rate is low, user needs to change this window.<br>
          - For example, when the sampling rate is ~1000 datapoints/second, a window of 100 datapoints seems ideal to use.<br>
          - Neurophotometrics data is typically sampled at 20 datapoints/ seconds. In that case, user can use a window of maybe 5 or 10          datapoints

* _z_score and/or ΔF/F? (PSTH)_ : This parameter determines whether z-score, ΔF/F, or both will be used to generate peri-stimulus time histograms (PSTHs)

* _z_score and/or ΔF/F? (transients)_ : This parameter determines whether z-score, ΔF/F, or both will be used for transients detection

* _z-score plot and/or ΔF/F plot?_ : This parameter which determines whether data will be plotted as z-score,  ΔF/F plot, or both during analysis

* _Moving Window for transients detection (int)_ : Transients in the z-score and/or ΔF/F are detected using this moving window. Default is 15 seconds. You may need to adjust this parameter for accurate peak detection depending on how frequent the transients in your data are.

* _removeArtifacts?_ : Make this parameter **True** if there are artifacts you would like to remove. This parameter should initially be set as **False**

* _Z-score Parameters_ : GuPPy offers three different computational methods for calculating z-scores. The default is 'standard z-score' and we suggest leaving the default unless you have a specific reason to select another option ('baseline z-score' or 'modified z-score'). For a description of the options to help you decide, please see the ['Things to keep in mind'](https://github.com/LernerLab/GuPPy/wiki/Things-to-keep-in-mind) page of this Wiki.

* _PSTH Parameters_ : To plot peri-stimulus/event time histograms (PSTHs), set the window of time you would like to look at around each timestamp by entering the seconds before the timestamp to include (default is 10) and the seconds after (default is 20). The time interval parameter determines how far apart two timestamps must be to be counted (default is 2 seconds, so for example, if there are two timestamps that are only 1s apart in your data, only the first of these will be used in calculation of the PSTH if the time interval is set to 2). The time to bin PSTH trials parameter will bin the PSTH trials in that time window (default is 0 mins, in which case nothing will happen and all the data will be used to generate the PSTH. If the parameter is changed to 10 mins, for example, GuPPy will make PSTHs averaging trials in 10 min bins of time. The PSTHs for these different bins can then be visualized in the Visualization step.)

* _Baseline Parameters_ : If values are entered here, GuPPy will do a baseline correction for each trial to be included in the PSTH, using the specified time window as the baseline period. The default is to use the 5s before the timestamp (-5s to 0s). The baseline time window must be within the PSTH time window selected above.

* _Peak and AUC Parameters_ : GuPPy can find peaks in the PSTH trace within 5 separate specified windows. For example, it is initially set to find the peak values from -5-0s, 0-3s, and 5-10s. GuPPy will also compute the area under the curve (AUC) for each of the specified windows entered here.

**Under Group Analysis:**

* _Average Group?_ : Make this parameter **True** to find the average of multiple recording sessions. This parameter should be set to **False** until all your individual recording sessions have been analyzed. Come back to set it to True in Step 8: Group Analysis.

**Under Visualization Parameters:**

* _z-score or ΔF/F? (for visualization)_ : This parameter determines whether data will be plotted as z-score or ΔF/F during visualization (in Visualization GUI)

* _Visualize Average Results?_ : Make this parameter **True** to visualize the average analysis results, if averaging multiple recordings during Group Analysis (Leave it as **False** until Step 8).

**[Step 2 Video Reference: Explaining Input Parameters GUI tutorial video](https://youtu.be/A3wfkG4n7J8)**