The First step is to download and install Madgraph into the public directory. Install Madgraph by copying the following command into the terminal:
```
/afs/cern.ch/user/z/zflowers/public/InstallMadgraph/install_madgraph.sh
```
Move into the newly created MadGraph folder and clone the git repository:
```
cd MadGraph
```
```
git clone https://github.com/joshdijkstra/Delphes_CMP.git
```
To run Madgraph use:
```
source ~/.bash_madgraph
cd MG5_aMC_v2_6_7/
./bin/mg5_aMC
```
You will then need to install the following packages using the commands and following terminal instructions (if any):
```
install pythia8
```
```
install Delphes
```
```
install pythia-pgs
```
After installing the packages restart the Madgraph terminal.
```
quit
```

***

Additional packages you might want to install:
```
install MadAnalysis5
```
```
install ExRootAnalysis
```