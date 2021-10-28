a. Please read all the instructions provided in different GUIs of GuPPy. If you think instructions provided in the GUIs are confusing please send us your feedbacks and we are always happy to take those feedbacks into consideration.

b. How does the filtering of different channels take place ?

- GuPPy uses zero phase moving average linear digital filter to filter out the data.
- Moving average filter requires a window to be set while using the filter. The default window GuPPy uses is 100 datapoints.
- User will be required to change this parameter based on the sampling rate of their data.
- For example, when sampling rate is almost 1000 datapoints/second, window of 100 datapoints seems ideal to use.

c. What's happening in the analysis when user is not using isosbestic control channel (setting parameter Isosbestic Control Channel? = False) ?

- GuPPy will figure out that there is no isosbestic control channel.
- It will create isosbestic control channel by fitting an exponential function to signal channel and save that new information into the output folder.
- All the other process like artifacts removal and computation of ΔF/F will use this new control channel.

d. How the artifacts removal process is carried out ?

- As mentioned before, user is required to select chunks of data which does not have artifacts in the artifact removal process.
- After those chunks are selected, computation of ΔF/F is carried out for each chunk separately and finally all the chunks are concatenated together.
- z-score for the full ΔF/F trace is computed to get the final z-score of that trace.

e. How does the z-score computation happens ?

- GuPPy calculates z-score for the whole recording session.
- GuPPy provides three different computation methods to compute the z-score
- These computation methods are as described in the table below.

|                  	| pros                                                                                                                	| cons 	| formula                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          	|
|------------------	|---------------------------------------------------------------------------------------------------------------------	|------	|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| standard z-score 	| 1. Useful <br>for extracting <br>continuous values<br>for analysis.<br>2. Widely used and <br>easily<br>interpreted 	|      	| <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;\large&space;\begin{array}{l}&space;{\color{White}\frac{x_{i}-\mu&space;}{\sigma};}&space;\\&space;{\color{White}&space;\mu&space;=&space;\textsl{mean&space;of&space;trace},}&space;\\&space;{\color{White}&space;\sigma&space;=&space;\textsl{standard&space;deviation&space;of&space;trace}}&space;\end{array}" title="\large \begin{array}{l} {\color{White}\frac{x_{i}-\mu }{\sigma};} \\ {\color{White} \mu = \textsl{mean of trace},} \\ {\color{White} \sigma = \textsl{standard deviation of trace}} \end{array}" />                                                                                                                                       	|
| baseline z-score 	|                                                                                                                     	|      	| <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;\large&space;\begin{array}{l}{\color{White}&space;\frac{x_{i}-\mu_{baseline}}{\sigma&space;_{baseline}};}\\&space;{\color{White}&space;\mu_{baseline}\textsl{=&space;mean&space;of&space;baseline&space;period,}}\\&space;{\color{White}&space;\sigma&space;_{baseline}\textsl{=&space;standard&space;deviation&space;of&space;baseline&space;period}}&space;\end{array}" title="\large \begin{array}{l}{\color{White} \frac{x_{i}-\mu_{baseline}}{\sigma _{baseline}};}\\ {\color{White} \mu_{baseline}\textsl{= mean of baseline period,}}\\ {\color{White} \sigma _{baseline}\textsl{= standard deviation of baseline period}} \end{array}" />                   	|
| modified z-score 	|                                                                                                                     	|      	| <img src="https://latex.codecogs.com/svg.latex?\fn_phv&space;\large&space;\begin{array}{l}&space;{\color{White}\frac{\textsl{0.6745}\left&space;(x_{i}-\tilde{x}\right&space;)}{\textsl{MAD}};}\\&space;{\color{White}&space;\tilde{x}&space;=&space;\textsl{median&space;of&space;the&space;trace},}\\&space;{\color{White}&space;\textsl{MAD}&space;=&space;\textsl{median&space;absolute&space;deviation&space;of&space;trace}}&space;\end{array}" title="\large \begin{array}{l} {\color{White}\frac{\textsl{0.6745}\left (x_{i}-\tilde{x}\right )}{\textsl{MAD}};}\\ {\color{White} \tilde{x} = \textsl{median of the trace},}\\ {\color{White} \textsl{MAD} = \textsl{median absolute deviation of trace}} \end{array}" /> 	|