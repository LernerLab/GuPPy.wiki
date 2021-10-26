a. Click on **Open Storenames GUI**. A separate 'Storenames GUI' window will pop up in a new tab for each folder selected for analysis. Save Storenames in all the windows <br>

b. When user opens the Storenames GUI, all the basic instructions to save the storenames are provided in the GUI window itself <br> 
- If user is using 'csv' files as the input, the names of those files will be reflected as storenames 

c. Select all the relevant storenames for the analysis in the GUI and save it to a file. After clicking save, the GUI window will look like the screenshot below <br>
![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Storenames_GUI.png)

d. Click to load storenames <br>

e. Enter names of storenames as you want them to appear (using convention detailed in GUI) <br>
- After your first use, GuPPy will remember your choices for previous saved storenames and generate a pop up menu to easily reselect them <br>

> _Note: There may be instances where you want to use a specific storename more than once. If that is the case:_
> - At the top, there is a bar named 'Select Storenames which you want more than once'. When you click that bar, a drop down menu will appear with all of the storenames from your collected data <br>
> - Select the specific storename(s) that you want to use more than once <br>
> - Below this bar, there is another bar named 'Number of times you want the above storename' <br>
> - Write in the number of times you want to repeat the storename(s) <br>
> - Here is an example scenario: let's say I have the storenames Dv1A, Dv2A, Dv3A. For this data, Dv1A represents the isosbestic control while Dv2A and Dv3A represent signal data from one brain area that has two different fluorescent indicators (ex dLight and RCaMP). Now, I want to treat Dv1A as my control channel for both Dv2A and Dv3A. Below is how I would save the storenames for this scenario:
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