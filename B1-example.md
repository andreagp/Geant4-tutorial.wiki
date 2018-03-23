Once every thing is configured, in a terminal go the directory where you would like to clone Geant4-tutorial:

`git clone git@github.com:andreagp/Geant4-tutorial.git`

`cd Geant4-tutorial/B1/`

`git status` to confirm you are in master branch, then create your own branch

`git checkout -b dev-yourusername`

`git status` and confirm you are in the new branch

Now create a build directory:

`mkdir ./../B1-build`

`cd ./../B1-build`

Build and compile example: 

`cmake -DGeant4_DIR=$G4DIR ./../B1/`

`make` 

Run example" 

`./exampleB1`

You should see a Qt4 window with the geometry of the simulation. In the Qt4 windows, type:

`/run/beamOn 200`