Open Madgraph:
```
source ~/.bash_madgraph
cd Madgraph/MG5_aMC_v2_6_7/
./bin/mg5_aMC
```
Import the model for the dark matter
```
import model ../Delphes_CMP/DM/
```
Select the process to be generated, one of the following:
```
generate p p > ~chi+ ~chi-
```
```
generate p p > ~chi+ ~chi-, (~chi+ > phi1+ ~Psi), (~chi- > phi1- ~Psi~) 
```
```
generate p p > ~chi+ ~chi-, (~chi+ > phi1+ ~Psi , phi1+ > mu+ nn2 , phi1+ > e+ nn1 , phi1+ > ta+ nn3 ), (~chi- > phi1- ~Psi~, phi1- > mu- nn2~ , phi1- > e- nn1~ , phi1- > ta- nn3~ )
```
Save the process by outputting it to a specified folder, the naming convention suggests the process followed by the energy, for example:
```
output ppTOchi+chi-_13TeV
```
Launch the application runner for MadGraph with:
```
launch ppTOchi+chi-_13TeV
```
Switch the application to turn on Pythia6 and Delphes so that the display is as follows by cycling through the number keys for the appropriate section:

![](https://i.postimg.cc/Hs4WYnGF/image.png)

Press `0` to continue and next select the ATLAS delphes card with a link to the [following file][following file] in Delphes directory (capitalisation depends on delphes directory installed in MG5_aMC_v2_6_7/) that was installed previously.
```
Delphes/cards/delphes_card_ATLAS.tcl
```
Press `0` again to run the process

[Following File]:https://github.com/delphes/delphes/blob/master/cards/delphes_card_ATLAS.tcl

