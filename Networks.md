Code used to train algorithms used in InstaRec. The Training.java class provides an example on how to set up training code. Plots are written by default to the plots/ directory. The output path of the networks is a user specified argument -o , which should be in etc/networks/ if the networks are intended to be preserved.

## TrainingClusterFinder

Code used to train the algorithm to predict cluster positions in the ECAL and FTOF from a DC track. This relies on datasets created with the ClusterMatchingDataProvider. Training is done for positive and negative tracks separately. Training is first done for all sectors. The resulting algorithm is used in transfer learning for each individual sector, to have algorithms tuned to the individual sectors. The algorithm  takes in 6 numbers, ie the average wire position of a track in each DC superlayer. The algorithm outputs 11 numbers, the cluster position in each ECAL layer, the cluster position in panel 1-b (layer 2) of the FTOF and the path to the FTOF. The network is set up with four hidden layers with 12, 36, 27, 18 nodes each. The class can also produce training validation plots that are the difference in strips, components or cm between the true and predicted cluster positions and path.

## TrainingElPID

Code used to train the algorithm to predict if a track belongs to an electron or not. This relies on datasets created with the ElPIDDataProvider. Training is first done for all sectors. The resulting algorithm is used in transfer learning for each individual sector, to have algorithms tuned to the individual sectors. The algorithm takes in 51 numbers:
* The energy deposition in the PCAL, ECIN, ECOUT (3 features)
* The position of clusters in each layer of the ECAL (9 features)
* The number of strips in clusters in each layer of the ECAL (9 features)
* The average wire position in each DC superlayer (6 features)
* The ADC value in each HTCC mirror in the same sector as the track, the sector before and the sector after (24 features)

The algorithm predicts two labels, the first is 0 is a track belongs to an electron and 1 otherwise, the second label is the opposite. The network is set up with four hidden layers with 35, 20, 10, 5 nodes each. The class can also produce training validation plots that are a histogram of the network output for the electrons and non electrons and plots of the efficiency and purity as a function of the threshold placed on the output to separate electrons from non electrons.