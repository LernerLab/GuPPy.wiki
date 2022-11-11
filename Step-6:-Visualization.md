a. After the analysis is done, click on the button **Open Visualization GUI** <br>

b. The Visualization GUI window will open in a new tab. In the Visualization GUI window, there are two tabs at the top left: PSTH and Heat Map <br>

c. PSTH tab will look as shown below. In the PSTH tab, the user can visualize: <br>
* PSTH mean trace plot 
* All the PSTH traces with mean
* Combined plots for multiple events 
* Any number of PSTH traces together based on user choice

To view multiple events in the bottom plot, move available events to the right using the '>>' button. To remove events from the multiple events plot, using the '<<' button.

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Visualization_PSTH.png)

d. Visualization GUI PSTH Options Explanation: <be>

* _Event Selector_ : Choose an event from the pulldown menu to display

* _X and Y_ : X is set to timestamps, but is converted to seconds on the graphs below. Y is set to show the mean trace, but individual traces can be selected from the pulldown menu to inspect them one-by-one. The 'All' option can be selected to show all the individual traces with the mean.

* _X Limit and Y Limit_ : The user can change the range of the x-axis & y-axis as desired using the provided sliders. Note that you can also use the box zoom and wheel zoom options available on the right of the plots. Using these options will not change the appearance of the sliders. However, if you adjust the sliders again, the plot will update based on the sliders.

* _Width Plot and Height Plot_ : The user can customize the size of the plot using these options. 

* _Y Label_ : The plot by default simply labels the y-axis as 'y'. The user can change it here if desired. 

* _Save options_ : The user can decide to save the visualizations generated  as 'png', 'svg' or in both formats using this dropdown menu. Once you are ready to save, click the 'Save' button below. You can also use the save buttons located to the right of each plot. <br>

e. The Heat Map tab will look as shown below. In the Heat Map tab, the user can generate heatmaps showing all the events making up a PSTH in order of their occurrence, from top to bottom. <br>

![alt-text](https://github.com/LernerLab/GuPPy/blob/main/GuPPy/images/Visualization_Heatmap.png)

f. Visualization GUI Heatmap Options Explanation: <be>

* _Event Selector_ : Choose an event from the pulldown menu to display

* _Color Map_ : Choose a color map to use for your visualization. It is important to choose a good colormap to accurately represent your data. For many applications, a perceptually uniform colormap is the best choice; i.e. a colormap in which equal steps in data are perceived as equal steps in the color space.
> - By default, GuPPy selects Plasma <be>
> - We recommend using one of these four colormaps : Plasma, Magma, Inferno or Viridis <br>
> - You can do some digging about which colormap is most suitable by reading some documentation online. Here are few links which may help : <br>
> [http://holoviews.org/user_guide/Colormaps.html](http://holoviews.org/user_guide/Colormaps.html)<br>
> [http://inversed.ru/Blog_2.htm](http://inversed.ru/Blog_2.htm)

* _Save Options_ : The user can decide to save the heatmap visualization as 'png', 'svg' or in both formats using this dropdown menu. Once you are ready to save, click the 'Save' button to the right.

* _Width Heatmap and Height Heatmap_ : Use these pulldown menus to change the size of the heatmap.

f. All plots saved from the Visualization GUI will be saved into a 'saved_plots' folder within the output folder generated during earlier steps.