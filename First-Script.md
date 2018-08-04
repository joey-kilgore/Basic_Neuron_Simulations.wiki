# Running the First Script
This FirstScript.py was created by going through the NEURON + Python Basics documentation provided at the link below  
[NEURON + Python Basics](https://neuron.yale.edu/neuron/static/docs/neuronpython/firststeps.html)  
Many 'aside' steps were skipped, so going back and adding them and seeing what happens is strongly encouraged.  

The first key thing after downloading and opening the script, is to read through and understand what is happening.  
1. The neuron is being created using HOC. Starting with the soma, and then adding a passive leak channel  
2. Then the synapse is being setup. Specifically an Alpha Synapse whose documentation can be found [HERE](https://neuron.yale.edu/neuron/static/py_doc/modelspec/programmatic/mechanisms/mech.html#AlphaSynapse), but it functions
as a point current source for the simulation      
3. Then the vectors are created, and set to record the time (s) and voltage (mV)    
4. The simulation is started  
5. Finally there is the output  
&nbsp;&nbsp;  First the Python generated graph is created:
![alt text](https://github.com/mrjoeboo123/Basic_Neuron_Simulations/blob/master/Graphs/FirstScript.jpeg "FirstScript.py Graph")  
&nbsp;&nbsp;  Then the data can be saved to file is generated: [Link to full CSV file](https://github.com/mrjoeboo123/Basic_Neuron_Simulations/blob/master/Data/FirstData.csv)    
0.0,-65.0  
0.025,-65.12195121951218  
0.05,-65.24092801903626  
0.075,-65.35700294540122  
0.09999999999999999,-65.47024677600118  
0.12499999999999999,-65.58072856195236  
0.15,-65.6885156701974  
0.17500000000000002,-65.79367382458281  
0.20000000000000004,-65.89626714593443  
0.22500000000000006,-65.99635819115552  

This simulation is just a basic introduction to building a neuron and making sure everything is up and running properly.  

## Running R  
The R code within the FirstScript folder can easily be opened in Visual Studio, by opening the .sln file  
The three graphs below will be generated (no special data analysis just straight data visualization)  
![alt text](https://github.com/mrjoeboo123/Basic_Neuron_Simulations/blob/master/Graphs/FirstScriptR/plot0.jpeg "Plot0 Graph")  
![alt text](https://github.com/mrjoeboo123/Basic_Neuron_Simulations/blob/master/Graphs/FirstScriptR/plot1.jpeg "Plot1 Graph")  
![alt text](https://github.com/mrjoeboo123/Basic_Neuron_Simulations/blob/master/Graphs/FirstScriptR/plot2.jpeg "Plot2 Graph")  
