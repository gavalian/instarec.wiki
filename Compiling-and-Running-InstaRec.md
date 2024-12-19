The InstaRec code is compiled with maven, using the pom.xml file. The pom file retrieves the j4np library which contains eg the implementation of the tracking algorithms and tools to read hipo files. It also installs and package the code into a jar file.

To run the main function of a specific class you can change [the main class specified in the pom file](https://github.com/gavalian/instarec/blob/e10eba290d6a3a0189d18f20c8d08173e8a95428/pom.xml#L40).

The code can be compiled with eg:
> mvn install
> mvn install -U
> mvn package

NB: the -U option will update libraries.

The code can then be run with eg:
> java -jar target/instarec-1.1.1-jar-with-dependencies.jar
