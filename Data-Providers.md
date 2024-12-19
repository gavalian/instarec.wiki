Data Providers aim to convert the output of workers into training data. The DataProvider.java class shows an example data provider.

# List of Data Providers:

## ClusterMatchingDataProvider

This creates output csv files with the ECAL and FTOF cluster finding training data. The aim of the associated algorithm is to predict the position of clusters in each layer of the ECAL and FTOF from a track described by its average wire position in each DC superlayer. The data provider requires a hipo file with the bank created by the ConverterWorkerParticleCFTraining (32200,99). Note that this bank contains the ECAL cluster positions in local position units (eg LU, LV, LW), these are translated into strip numbers using the LtoStrip_convTable.csv which was created from the CLAS12 ECAL geometry in [coatjava](https://github.com/JeffersonLab/coatjava). The only requirement to create the training sample is having tracks that all layers in the ECAL and the panel 1-b (layer 2) in the FTOF. Output files are written for positive particles, negatives particles, and then particles in a specific sector for positives or negatives. The path to the output directory is a user specified argument labelled -o. The output csv files will contain a maximum of N rows (which can be modified in the code, set to 150000 by default), each row has average wire position in each DC superlayer and the cluster position in strips for the nine layers of the ECAL, the FTOF component and the path to the FTOF.

##ElPIDDataProvider

This creates output csv files with the electron PID training data. The aim of the associated algorithm is to predict whether a negative track belongs to an electron or any other particle type. The data provider requires a hipo file with banks created by the ConverterWorkerParticleCFTraining (32200,99), the ClusterFinderWorkerECAL (322000,2) and the ConverterWorkerHTCC (32200,98). The training data will contain in total 51 variables associated to a track that are used to identify particles as electrons or not. These are (in order):
* The energy in the PCAL, ECIN, ECOUT (3 features)
* The position of clusters in each layer of the ECAL (9 features)
* The number of strips in clusters in each layer of the ECAL (9 features)
* The average wire position in each DC superlayer (6 features)
* The ADC value in each HTCC mirror in the same sector as the track, the sector before and the sector after (24 features)

Added to these 51 features are two labels. The first is 0 if a track belongs to an electron, 1 otherwise. The second label is the opposite of the first. The output files are balanced to have as many tracks belonging to electrons as tracks belonging to non electrons. The output csv files will contain a maximum of N rows (which can be modified in the code, set to 300000 by default). Output files are for all particles and for particles in a specific sector.