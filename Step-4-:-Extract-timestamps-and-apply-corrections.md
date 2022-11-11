a. In the Input Parameters GUI, click on the button **Extract timestamps and its correction** <br> 

b. In this step, GuPPy will eliminate the first few seconds of data (set by user in the Input Parameters GUI) and will do the timestamps correction for the eliminated data <br> 

c. GuPPy will display the signals that have been extracted for the user to inspect. <be>

_If everything looks good, you can proceed to the next step (Step 5)._ <be>

If you see artifacts in the control and signal channel plot (as shown in the screenshot below), you can use GuPPy's artifact correction feature to select chunks of data you would like to keep, while excluding portions of the recording that have large artifacts. To do this artifact correction, follow the steps below:
- Select chunks of the data which do not have artifacts (i.e., chunks to KEEP) by moving the cursor on the plot to the start of the chunk and hitting the 'space-bar' on the keyboard
- Then move the cursor on the plot to the end of the chunk and again hit the 'space-bar' on the keyboard 
- If you make a mistake and want to delete a particular coordinate, press the 'd' key on the keyboard. After chunk selection, close the window
- Closing the window will save the coordinates of all the chunks in a file <br>

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_chunk_selection.png)

d. After selecting the chunks you want to keep, go back to the Input Parameters GUI and set the **removeArtifacts?** option to 'True', select **removeArtifacts method** and then click on the button **Extract timestamps and its correction** again <br>

> **Note:**
> * Using **concatenate** method, all the selected chunks will be concatenated together.
> * Using **replace with NaN** method, all the bad chunks (chunks with artifacts) will be replaced by NaN

e. After Artifacts removal using **concatenate** method, control and signal plot will look as shown below. Please note that the plot is plotted by just concatenating all the selected chunks <br>

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/control_signal_artifacts_removal.png)

f. After Artifacts removal using **concatenate** method, control and signal will look as shown below.

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/artifacts_removal_replace_nan.png)

g. In artifacts removal, ΔF/F is calculated for all the chunks separately. In case of **concatenate** method, all the chunks are concatenated together to get a final ΔF/F trace. In case of **replace with NaN** method, all the chunks will be shown separately and bad chunks with NaN values. Using this final ΔF/F trace, z-score is computed. <br>

g. Now you can proceed to Step 5!