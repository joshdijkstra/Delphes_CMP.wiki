This section discusses the analysis of the output.
The first step is to move to the directory where the output of the process is stored. First navigate to the directory created specifically for the process in the last few steps, e.g.
```
cd ppTOchi+chi-_13TeV/Events/run_01
```
Where `run_01` is the run number for the particular execution. You will now want to move the output file found in this directory (typically of the name `tag_1_delphes_events.root`) into your delphes directory:

```
mv tag_1_delphes_events.root ../../../Delphes/ # If following same pathing format 
cd ../../../Delphes
```
Copy the [following file][following file] into this directory.
```
cp ../../Delphes_CMP/AnalysisCPP.cpp . 
```
Start up root with:
```
root
```
Run the analysis script with the following command in the root terminal:
```
.X AnalysisCPP.cpp("tag_1_delphes_events.root")
```
The final file will be called `ntuple_delphes.root`.

# Event Display

## ATLAS Geometry

For a 3D schematic of the ATLAS detector inside of root copy the [this file][this file] into the working directory and open root.
```
root
```
Execute the script inside root:
```
.x geom_atlas.C
``` 
You should see the following diagram:

![](https://i.postimg.cc/ZnZRMrK4/image.png)

## Events Tracks

To get a 3D view of the events created by delphes run the following commands in the Delphes directory:
```
make display
root -l examples/EventDisplay.C'("cards/delphes_card_ATLAS.tcl","tag_1_delphes_events.root")'
```
You should be able to see a similar schematic depending on the input file:

![](https://i.postimg.cc/MK24g9Sy/image.png)


[following file]:https://github.com/joshdijkstra/Delphes_CMP/blob/main/BranchAnalysis.C