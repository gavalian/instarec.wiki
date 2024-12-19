Validators aim to validate the InstaRec algorithms. These should be run on the output of eg the RunAppValidation runner. Plots are written by default to the plots/ directory.

## ClusterMatchingValidator

This validator produces histograms of the difference between the true and predicted cluster positions in the ECAL and FTOF, and the path to the FTOF. This requires a file with the banks created by the ConverterWorkerParticleCFTraining (32200,99) and the ClusterFinderWorkerECAL (322000,2) and ClusterFinderWorkerFTOF (322000,3).