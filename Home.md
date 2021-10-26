# GuPPy - Guided Photometry Analysis in Python

* GuPPy installation instructions can be found via this link: [GuPPy Installation](https://github.com/LernerLab/GuPPy/blob/main/README.md) <br>

### [Step 1: Running GuPPy (after installation)](https://github.com/LernerLab/GuPPy/wiki/Step-1-:-Running-GuPPy-(after-installation)) <br>

### [Step 2 : Save Input Parameters using Input Parameters GUI](https://github.com/LernerLab/GuPPy/wiki/Step-2-:-Save-Input-Parameters-using-Input-Parameters-GUI)

### [Step 3 : Save storenames using Storenames GUI](https://github.com/LernerLab/GuPPy/wiki/Step-3-:-Save-storenames-using-Storenames-GUI) <br>

### [Step 4 : Read raw data](https://github.com/LernerLab/GuPPy/wiki/Step-4-:-Read-raw-data) <br>

### [Step 5 : Extract timestamps and apply corrections](https://github.com/LernerLab/GuPPy/wiki/Step-5-:-Extract-timestamps-and-apply-corrections) <br>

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