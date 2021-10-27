a. Please read all the instructions provided in different GUIs of GuPPy.

b. What's happening in the analysis when user is not using isosbestic control channel (setting parameter Isosbestic Control Channel? = False) ?

- GuPPy will figure out that there is no isosbestic control channel.
- It will create isosbestic control channel by fitting an exponential function to signal channel and save that new information into the output folder.
- All the other process like artifacts removal, computation of 