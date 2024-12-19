
***
The InstaRec code is compiled with maven, using the pom.xml file. The pom file retrieves the j4np library which contains eg the implementation of the tracking algorithms and tools to read HIPO files. It also installs and package the code into a jar file.

To run the main function of a specific class you can change [the main class specified in the pom file](https://github.com/gavalian/instarec/blob/e10eba290d6a3a0189d18f20c8d08173e8a95428/pom.xml#L40). Note that certain classes will take in arguments which should be passed at run time as showed below. They may also require data files whose path are hardcoded in their main functions and should be changed. To go through the whole chain of training and validating the InstaRec algorithms, the following scripts can be set as the main classes:
* RunAppCFTraining - create the dataset & train the ECAL & FTOF cluster finder algorithm
* RunAppElPIDTraining - create the dataset & train the electron PID algorithm
* RunAppValidation - produce a HIPO containing the output of InstaRec algorithms and produce validation plots

## Useful commands

The code can be compiled with eg:
```
mvn install
mvn install -U
mvn package
```

NB: the -U option will update libraries.

The code can then be run with eg:
```
java -jar target/instarec-1.1.1-jar-with-dependencies.jar
```

To pass an argument when running the code you can do eg:
```
java -jar target/instarec-1.1.1-jar-with-dependencies.jar arg
```

Certain classes require certain arguments, eg an output path 'o'. You can run these with eg:
```
java -jar target/instarec-1.1.1-jar-with-dependencies.jar -o /output/path/
```

