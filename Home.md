Welcome to the InstaRec wiki!

The aim of this repository is to provide software for the CLAS12 online reconstruction framework: InstaRec.

The software is written in Java, and compiled with Maven. The top level of the repository is organised as follows:
* pom.xml - file used to compile the code
* documents/ - written resources such as CHEP proceedings or publications.
* etc/networks - neural networks used in InstaRec
* src - source code
* plots - Empty directory, present by default for the output of validation tools

The source code found in src/main/java/j4np/instarec is organised as follows:
* workers - code used to the process data in HIPO or evio format. These implement InstaRec.
* data - data providers used to parse HIPO files produced by the workers into training data.
* networks - code used to train the cluster finding and PID algorithms.
* validation - code used to validate the training and online reconstruction.



Please find further reading material below:
* [G. Gavalian, P. Thomadakis, A. Angelopoulos, N. Chrisochoides, R. De Vita, V. Ziegler, CLAS12 Track Reconstruction with Artificial Intelligence, arXiv e-prints arXiv:2202.06869v3 (2022).](https://arxiv.org/abs/2202.06869)
* [P. Thomadakis, A. Angelopoulos, G. Gavalian, and N. Chrisochoides, Using Machine Learning for Particle Track Identification in the CLAS12 Detector, Comp. Phys. Comm. 276, 108360 (2022).](https://www.sciencedirect.com/science/article/pii/S0010465522000790?via%3Dihub)
* [P. Thomadakis, A. Angelopoulos, G. Gavalian, and N. Chrisochoides, De-Noising Drift Chambers in CLAS12 Using Convolutional Auto Encoders, Comp. Phys. Comm. 271, 108201 (2022).](https://www.sciencedirect.com/science/article/pii/S0010465521003131?via%3Dihub)
* [P. Thomadakis, K. Garner, G. Gavalian, and N. Chrisochoides, Charged Particle Reconstruction in CLAS12 Using Machine Learning, Comp. Phys. Comm. 287, 108694 (2023).](https://www.sciencedirect.com/science/article/pii/S0010465523000395?via%3Dihub)
* [ G. Gavalian, Real-time charged track reconstruction for CLAS12, JINST 19 C05050 (2024).](https://iopscience.iop.org/article/10.1088/1748-0221/19/05/C05050) 
* [R. Tyson, G. Gavalian, Online Electron Reconstruction at CLAS12, CHEP2024 Presentation](https://indico.cern.ch/event/1338689/contributions/6015442/)
