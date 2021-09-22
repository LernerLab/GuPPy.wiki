# GuPPy - Guided Photometry Analysis in Python

* Step 1 : [Save Input Parameters using Input Parameters GUI](https://github.com/LernerLab/GuPPy/wiki/Step-1-:-Save-Input-Parameters-using-Input-Parameters-GUI)<br>
  * In the individual analysis section of the GUI, navigate to data location (using down arrow) and select one or more folders to analyze<br>
  * Select appropriate options and save to file by clicking on 'Save' button<br>
  * Whenever options are changed in the process, save to file by clicking on 'Save' button<br>
  _Note: removeArtifacts should be set to 'False' initially_
  * [Explaining Input Parameters GUI tutorial video](https://youtu.be/A3wfkG4n7J8)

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
* Step 4 : [Extract timestamps and its correction](https://github.com/LernerLab/GuPPy/wiki/Step-4-:-Extract-timestamps-and-its-correction)<br>
  * Click Extract timestamps and its correction button to run this step<br>
  * This step also involves artifacts removal (skip if unnecessary)<br><br>
  **Remove Artifacts :**  [Artifacts Removal tutorial video](https://youtu.be/OKiRZZxKj6Y)<br> 
    1. Select data to be analyzed by moving the cursor (on either control or signal trace) to desired start point and hitting any key. A line will appear marking this location.<br>
    2. Move cursor to end point and hit 'Space' key. A line will appear marking end location.<br>
    3. Repeat as needed for "chunks" of data to keep.<br>
    4. Close window.<br>
    5. Set removeArtifacts to 'True'<br>
    6. Save Input Parameters file and run Step 4 again<br>
* Step 5 : [Compute PSTH](https://github.com/LernerLab/GuPPy/wiki/Step-5-:-Compute-PSTH)<br>
  * Click PSTH Computation button to run this step<br>
  * This step also involves Group Analysis<br><br>
  **Group Analysis :** [Group Analysis steps tutorial video](https://youtu.be/9JYt5k1zguw)<br>
    1. After running each individual dataset through processing above, go to Group Analysis section of the GUI<br>
    2. Navigate to analyzed data locations and select data to be averaged<br>
    3. Select appropriate options and save to file by clicking on 'Save' button<br>
       _Note : Set AverageforGroup to 'True'_<br>
    4. Run Step 5 again<br>
* Step 6 : [Visualization](https://github.com/LernerLab/GuPPy/wiki/Step-6-:-Visualization)<br>
  * Click on Open Visualization GUI to visualize the analyzed results
  * There are tabs for PSTHs and Heat Maps. Figures can be exported as png or svg