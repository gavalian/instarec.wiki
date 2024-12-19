Validators aim to validate the InstaRec algorithms. These should be run on the output of eg the RunAppValidation runner using the -in argument. Plots are written by default to the plots/ directory. 

## ClusterMatchingValidator

This validator produces histograms of the difference between the true and predicted cluster positions in the ECAL and FTOF, and the path to the FTOF. 

## ElPIDValidator

This validator produces a histogram of the output probability of the algorithm for electrons and non electrons, the efficiency and purity as a function of the threshold on the output used to separate electrons and non electrons, and the efficiency and purity in bins of momentum, theta, and phi. Tracks are required to be negative, matched to a reconstructed particle in the forward detector, to be in the fiducial region of the PCAL and to have at least one predicted clusters in at least one of the PCAL, ECIN, ECOUT and FTOF. Electrons are required to have non empty HTCC in the same sector as the track or the sectors before or after.

## RadPhotonValidators

This validator looks at electrons mis-identified by the offline reconstruction. These can be tagged by a photon in a small polar angular distance from a charged track. These tracks are required to not be IDed as electrons and the neutral should be IDed as a photon. The track should also have more than 60 MeV in the PCAL, having a sampling fraction above 0.15, non empty HTCC in the same sector as the track or those before/after, and to be in the PCAL fiducial region. This is done to ensure that the track is an electron that was mis-identified. Some further requirements are placed on the distance and angular distance between the electron and photon to remove some background. 

## SectorTrackingValidator

This validator aims to validate the use of InstaRec for the MesonEx or J/psi triggers. These require two non-electron tracks with given difference in sectors. The validator will plot InstaRec's efficiency in finding two tracks at a given sector difference by comparing the number of tracks at a given difference in InstaRec when there are two tracks at the same sector difference in the offline reconstruction. Some requirements are added to the make sure that these are good tracks (eg reasonable Kalman Filter chi^2, reasonable Vz...). The validator will plot the efficiency as a function of sector difference.

## TrackingValidator

This validator aims to validate the InstaRec tracking efficiency. The validator will plot the efficiency as a function of momentum, theta, phi. This can be done for a given charge or PID. The efficiency is calculated by measuring how many REC tracks have a matched InstaRec track, ie the efficiency is a measure of how often reconstructed tracks are found by InstaRec.  Some requirements are added to the make sure that these are good tracks (eg reasonable Kalman Filter chi^2, reasonable Vz...).


