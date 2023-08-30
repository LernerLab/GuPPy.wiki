# GuPPy - Guided Photometry Analysis in Python

* GuPPy installation instructions can be found via this link: [GuPPy Installation](https://github.com/LernerLab/GuPPy/blob/main/README.md) <br>
* The current version of GuPPy is v1.2.0 and the Wiki instructions refer to this version <br>

### Running GuPPy (after installation)
a. Open Anaconda Prompt window (for windows) or open terminal window (for Mac or Linux) <br>

b. Activate GuPPy environment with the following command: <br>  
```
conda activate guppy 
``` 
c. Navigate to location of GuPPy using the following command: <br> 
```
cd path_to_GuPPy_folder
```
   - Example: cd Documents/GuPPy-main

d. Update GuPPy conda environment using the following command: <br>
   - Note : filename in the command should be replaced by <b>spec_file_windows10.txt</b> or <b>spec_file_mac.txt</b> or <b>spec_file_linux.txt</b> (based on your OS) <br>
   - This command will initiate various transactions. Wait until they are all done <br>
   - If the Anaconda Prompt or Terminal window asks: Proceed ([y]/n)? Respond with y <br>
```
conda update -n guppy --file filename
```

e. Launch GUI using the following command: <br>
```
panel serve --show GuPPy/savingInputParameters.ipynb
```

[Step 1 : Save Input Parameters using Input Parameters GUI](https://github.com/LernerLab/GuPPy/wiki/Step-1-:-Save-Input-Parameters-using-Input-Parameters-GUI)

[Step 2 : Save storenames using Storenames GUI](https://github.com/LernerLab/GuPPy/wiki/Step-2-:-Save-storenames-using-Storenames-GUI) <br>

[Step 3 : Read raw data](https://github.com/LernerLab/GuPPy/wiki/Step-3-:-Read-raw-data) <br>

[Step 4 : Extract timestamps and apply corrections](https://github.com/LernerLab/GuPPy/wiki/Step-4-:-Extract-timestamps-and-apply-corrections) <br>

[Step 5 : Compute PSTH](https://github.com/LernerLab/GuPPy/wiki/Step-5-:-Compute-PSTH) <br>

[Step 6 : Visualization](https://github.com/LernerLab/GuPPy/wiki/Step-6:-Visualization) <br>

[Step 7 : Group Analysis](https://github.com/LernerLab/GuPPy/wiki/Step-7:-Group-Analysis)

[Things to keep in mind](https://github.com/LernerLab/GuPPy/wiki/Things-to-keep-in-mind)