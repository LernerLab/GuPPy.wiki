1) In the jupyter notebook, run the cell corresponding to **Extract timestamps and its correction**. 

2) In this step, GuPPy will eliminate the first few seconds of data (set by user in the Input Parameters GUI) and will do the timestamps correction for the eliminated data.

3) When execution of this step is completed, user will see windows pop up showing control and signal channel plot.

4) If user sees artifacts in the control and signal channel plot (as shown in the screenshot below), select chunks of the data which do not have artifacts by moving the cursor on the plot and hitting any key on the keyboard. After chunk selection, close the window. Closing the window will save the coordinates of all the chunks in a file. <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_chunk_selection.png)

5) Go to input paramters GUI, set the **removeArtifacts?** to 'True', save it to a file and run the cell corresponding to **Extract timestamps and its correction** again.

6) After Artifacts removal, control and signal plots will look as shown below. Please note that the plot is plotted by just concatenating all the selected chunks. <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_artifacts_removal.png)

7) In artifacts removal, ΔF/F is calculated for all the chunks separately. All the chunks are concatenated together to get a final ΔF/F trace. Using this final ΔF/F trace, z-score is computed.
 
