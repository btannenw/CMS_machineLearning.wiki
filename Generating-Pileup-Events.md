## Initial Set Up:

1. Download Pythia8 from here, and un-tar and configure it:  
`wget http://home.thep.lu.se/~torbjorn/pythia8/pythia8235.tgz` <br/>
`tar xzvf pythia8235.tgz`  
`cd pythia8235`  
`./configure --prefix=path_to_PYTHIA8_installation`  
`make`  

2. Set environment variable for the Pythia installation (NOTE: make sure the path is an absolute path!) and build DelphesPythia8  
`export PYTHIA8=path_to_PYTHIA8_installation`  
`make HAS_PYTHIA8=true DelphesPythia8`  

3. Edit the cards/delphes_card_CMS.tcl file to include:  
```
module TreeWriter TreeWriter {
  add Branch Delphes/stableParticles Particle GenParticle
}
```
4. Generate a MinBias file and convert into binary format:  
`./DelphesPythia8 cards/converter_card.tcl examples/Pythia8/generatePileUp.cmnd MinBias.root`  
`./root2pileup MinBias.pileup MinBias.root`  

## Configurations to generate pileup events:

1. Edit the cards/delphes\_card\_CMS\_PileUp.tcl file for these parameters: MeanPileUp, and PileUpDistribution.  
* MeanPileUp is the average expected number of pileups (we used 20 and 200). 
* PileUpDistribution can be set `0` for poisson distribution, and `1` for uniform distribution.

2. Run Delphes on sample with configured pileup:  
`./DelphesSTDHEP cards/delphes_card_CMS_PileUp.tcl NameofMinBiasFile.root eventFile.hep`