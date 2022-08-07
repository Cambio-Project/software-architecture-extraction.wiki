LibReDE is usually used in eclipse with a visual GUI-Editor.
However, to automatically use it in a convinient way, we use the provided command line interface by LibReDE.
To use that, the extractor needs a builded version of their [repository](https://bitbucket.org/librede/librede/src/master/).
Our project will ask for the path of the builded repository at runtime.

Details for installation:
1. Clone their repository on your computer (not too nested in your file structure, else the paths may become too long).
1. Stay at the master branch (or go to commit \"f16c2c1\" depending whether they changed their repository)
1. Go to the folder `tools.descartes.librede.releng` and build the library with Maven (run `mvn clean install -DskipTests` via a console in the respective folder)