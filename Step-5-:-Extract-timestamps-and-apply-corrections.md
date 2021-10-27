a. In the Input Parameters GUI, click on the button **Extract timestamps and its correction** <br> 

b. In this step, GuPPy will eliminate the first few seconds of data (set by user in the Input Parameters GUI) and will do the timestamps correction for the eliminated data <br> 

c. If user sees artifacts in the control and signal channel plot (as shown in the screenshot below):
- Select chunks of the data which do not have artifacts (ie, chunks to KEEP) by moving the cursor on the plot to the start of the chunk and hitting the 'space-bar' on the keyboard
- Then move the cursor on the plot to the end of the chunk and again hit the 'space-bar' on the keyboard 
- If you make a mistake and want to delete a particular coordinate, press the 'd' key on the keyboard. After chunk selection, close the window
- Closing the window will save the coordinates of all the chunks in a file <br>

**_Note: If no artifacts are present, skip to Step 6_ <br>**

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_chunk_selection.png)

d. Go to Input Parameters GUI, set the **removeArtifacts?** to 'True', click **Save Input Parameters** and then click on the button **Extract timestamps and its correction** again <br>

e. After Artifacts removal, control and signal plot will look as shown below. Please note that the plot is plotted by just concatenating all the selected chunks <br>

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_artifacts_removal.png)

f. In artifacts removal, ΔF/F is calculated for all the chunks separately. All the chunks are concatenated together to get a final ΔF/F trace. Using this final ΔF/F trace, z-score is computed <br>