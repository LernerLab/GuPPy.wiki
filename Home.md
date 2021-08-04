# GuPPy - Guided Photometry Analysis in Python

* Step 1 : [Save Input Parameters using Input Parameters GUI](https://github.com/LernerLab/GuPPy/wiki/Step-1-:-Save-Input-Parameters-using-Input-Parameters-GUI)<br>
  * Navigate to data location (using down arrow) and select one or more folders to analyze<br>
  * Select appropriate options and save to file by clicking on 'Save' button<br>
  _Note: removeArtifacts should be set to 'False' initially_

* Step 2 : [Save storenames using Storenames GUI](https://github.com/LernerLab/GuPPy/wiki/Step-2-:-Save-storenames-using-Storenames-GUI)<br>
  * Click Open Storenames GUI button<br>
  * Select desired storenames to be analyzed<br>
  * Click to load storenames<br>
  * Enter names of storenames as you want them to appear (using convention detailed in GUI)<br>
  * Select to 'create new' or 'overwrite' (for re-analysis)<br>
  * Click 'Save'<br>
  * Close GUI<br>
* Step 3 : [Read raw data](https://github.com/LernerLab/GuPPy/wiki/Step-3-:-Read-raw-data)<br>
  * Click Read Raw Data button to run this step<br>
  * This step just reads the raw data either TDT files or csv files or combination of both<br>
* Step 4 : [Extract timestamps and its correction](https://github.com/LernerLab/GuPPy/wiki/Step-4-:-Extract-timestamps-and-its-correction)<br>
  * Click Extract timestamps and its correction button to run this step<br>
  * This step involves getting rid of first few seconds and do timestamps correction<br>
  * It also involves artifacts removal (if present)<br><br>
  **Remove Artifacts :** <br>
    a) Select data to be analyzed by moving the cursor (on either control or signal trace) to desired start point and hitting any key. A line will appear marking this location.<br>
    b) Move cursor to end point and hit any key. A line will appear marking end location.<br>
    c) Repeat as needed for "chunks" of data to keep.<br>
    d) Close window.<br>
    e) Set removeArtifacts to 'True'<br>
    f) Save Input Parameters file and run Step 4 again<br>
* Step 5 : [Compute PSTH](https://github.com/LernerLab/GuPPy/wiki/Step-5-:-Compute-PSTH)
* Step 6 : [Visualization](https://github.com/LernerLab/GuPPy/wiki/Step-6-:-Visualization)