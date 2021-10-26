# GuPPy - Guided Photometry Analysis in Python

* GuPPy installation instructions can be found via this link: [GuPPy Installation](https://github.com/LernerLab/GuPPy/blob/main/README.md) <br>

### [Step 1: Running GuPPy (after installation)](https://github.com/LernerLab/GuPPy/wiki/Step-1-:-Running-GuPPy-(after-installation)) <br>

### [Step 2 : Save Input Parameters using Input Parameters GUI](https://github.com/LernerLab/GuPPy/wiki/Step-2-:-Save-Input-Parameters-using-Input-Parameters-GUI)

## Step 3 : Save storenames using Storenames GUI <br>

a. Click on **Open Storenames GUI**. A separate 'Storenames GUI' window will pop up for each folder selected. Save Storenames in all the windows <br>

b. When user opens the Storenames GUI, all the basic instructions to save the storenames are provided in the GUI window itself <br> 
- If user is using 'csv' files as the input, the names of those files will be reflected as storenames 

c. Select all the relevant storenames for the analysis in the GUI and save it to a file. After clicking save, the GUI window will look like the screenshot below <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Storenames_GUI.png)

d. Click to load storenames <br>

e. Enter names of storenames as you want them to appear (using convention detailed in GUI) <br>
 > There may be instances where you want to use a specific storename more than once. If that is the case:
> >  At the top, there is a bar named 'Select Storenames which you want more than once'. When you click that bar, a drop down menu will appear with all of the storenames from your collected data <br>
> > Select the specific storename(s) that you want to use more than once <br>
> > Below this bar, there is another bar named 'Number of times you want the above storename' <br>
> > Write in the number of times you want to repeat the storename(s) <br>
> > Here is an example scenario: let's say I have the storenames Dv1A, Dv2A, Dv3A. For this data, Dv1A represents the isosbestic control while Dv2A and Dv3A represent signal data from one brain area that has two different fluorescent indicators (ex dLight and RCaMP). Now, I want to treat Dv1A as my control channel for both Dv2A and Dv3A. Below is how I would save the storenames for this scenario:
```
{"storenames": ["Dv1A", "Dv2A", 
                "Dv3A", "Dv1A"], 
"names_for_storenames": ["control_DA", "signal_DA", 
                         "signal_RCAMP", "control_RCAMP", 
                         ]}
```

f. Select to 'create new' or 'overwrite' (for re-analysis) <br>

g. Click 'Save' <br>

h. Close GUI <br>

## Step 4 : Read raw data <br>

a. In the GUI, click on the button **Read Raw Data** <br>

b. This step will extract data from the TDT files corresponding to each storenames saved in the storenames file <br>

c. All the extracted data will be saved in hdf5 file in the output folder <br> 

d. If user is using 'csv' file (either for control channel, signal channel, TTLs or for everything), those files will be read in this step <br>

e. If user wants to use 'csv' file for the analysis, there is a specific structure of the 'csv' file which needs to be followed. Please look at the [Sample data](https://northwestern.box.com/s/pmzpqey540gkftka669frax84ofk5f4h) to see the structure of these files <br>

## Step 5 : Extract timestamps and its correction <br>

a. In the GUI, click on the button **Extract timestamps and its correction** <br> 
- This step also involves artifacts removal (skip if unnecessary) <br>

b. In this step, GuPPy will eliminate the first few seconds of data (set by user in the Input Parameters GUI) and will do the timestamps correction for the eliminated data <br> 

c. If user sees artifacts in the control and signal channel plot (as shown in the screenshot below), select chunks of the data which do not have artifacts by moving the cursor on the plot and hitting any key on the keyboard. After chunk selection, close the window. Closing the window will save the coordinates of all the chunks in a file <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_chunk_selection.png)

d. Go to input paramters GUI, set the **removeArtifacts?** to 'True', click **Save Input Parameters** and then click on the button **Extract timestamps and its correction** again <br>

e. After Artifacts removal, control and signal plot will look as shown below. Please note that the plot is plotted by just concatenating all the selected chunks <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_artifacts_removal.png)

f. In artifacts removal, ΔF/F is calculated for all the chunks separately. All the chunks are concatenated together to get a final ΔF/F trace. Using this final ΔF/F trace, z-score is computed <br>

## Step 6 : Compute PSTH <br>

a. Click PSTH Computation button to run this step <br>
- This step also involves Group Analysis <br>

b. After execution of this step, PSTH will be computed for each event. 

- The transients detection in z-score or/and ΔF/F will also be carried out

- The peak and area under the curve in the PSTH mean trace for each event will be computed as well

- The peak is found between the peak parameters set by the user in the Input Parameters GUI

- Area under curve for the PSTH mean trace is computed using the trapezoidal method, beginning from the start time (user-defined) till the user-defined end point time

- All the outputs in this step are either saved in 'csv' or 'h5' format which makes it easy for user to access it in other programming languages

c. For Group Analysis (average of multiple recording sessions):
1. Select all the folders for which you want to take the average in the Group Analysis section of Input Parameters GUI
2. Set the parameter **Average Group?** to **True** 
3. Run the cell corresponding to **Data Analysis** again

**[Step 6 Video Reference: Group Analysis steps tutorial video](https://youtu.be/9JYt5k1zguw)** <br>

## Step 7 : Visualization <br>

a. After the analysis is done, click on the button **Open Visualization GUI** <br>

b. Visualization GUI window will pop up. In the Visualization GUI window, there are two tabs PSTH and Heat Map <br>

c. PSTH tab will look as shown below. In the PSTH tab, user can visualize a) PSTH mean trace plot, b) All the PSTH traces with mean and c) combined plots for multiple events  <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Visualization_PSTH.png)

d. In the PSTH tab, user can change the y-label of the plots. The range of x-axis & y-axis and size of the plot can also be customized <br>

e. Heat Map tab will look as shown below. In the Heat Map tab, user can visualize heatmaps for all the events. User can change colormaps of heatmap and also change the size of the plot <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Visualization_Heatmap.png)

f. For better and accurate viewing of your heat-maps, we recommend to use either of these four colormaps : Plasma, Magma, Inferno or Viridis <br>
- By default, GuPPy selects Plasma for the heat-maps.<br>
- _Note : User can do some digging about which colormap is more suitable by reading some documentation online. Here are few links which may help :_<br>
[http://holoviews.org/user_guide/Colormaps.html](http://holoviews.org/user_guide/Colormaps.html)<br>
[http://inversed.ru/Blog_2.htm](http://inversed.ru/Blog_2.htm)

g. All the plots can be saved in either 'png', 'svg' or both formats

h. To visualize the results of Group Analysis (after the Group Analysis is done), set the parameter **Visualize Average Results?** to **True**, save it and open the Visualization GUI window