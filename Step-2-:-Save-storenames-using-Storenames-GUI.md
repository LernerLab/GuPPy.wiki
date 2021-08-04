1) Click on **Open Storenames GUI**. If user have selected multiple folders in the Input Parameters GUI, multiple Storenames GUI windows will pop up. Save Storenames in all the windows.

2) When user opens the Storenames GUI, all the basic instructions to save the storenames are provided in the GUI window itself.

3) If user is using 'csv' files as the input, the names of those files will be reflected as storenames.

4) Select all the relevant storenames for the analysis in the GUI and save it to a file. When user clicks on the save button, the GUI window will look as shown below. <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Storenames_GUI.png)

5) Sometimes users wants to select the same storename twice. In that case, select all the storenames which you want multiple times in the **Storenames to repeat** option. Also, provide number of times user wants to repeat the storenames corresponding to each storename.<br>
For example, if user have storenames like Dv1A, Dv2A, Dv3A. In this case, Dv1A represents control channel and Dv2A and Dv3A represents signal channel. Now, user wants to treat Dv1A as a control channel for both Dv2A and Dv3A. 
Storenames for this case will be saved as below.
```
{"storenames": ["Dv1A", "Dv2A", 
                "Dv3A", "Dv1A"], 
"names_for_storenames": ["control_DMS", "signal_DMS", 
                         "signal_DLS", "control_DLS", 
                         ]}
```