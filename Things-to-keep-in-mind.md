a. Please read all the instructions provided in different GUIs of GuPPy. If you think instructions provided in the GUIs are confusing please send us your feedbacks and we are always happy to take those feedbacks into consideration.

b. What's happening in the analysis when user is not using isosbestic control channel (setting parameter Isosbestic Control Channel? = False) ?

- GuPPy will figure out that there is no isosbestic control channel.
- It will create isosbestic control channel by fitting an exponential function to signal channel and save that new information into the output folder.
- All the other process like artifacts removal, computation of 