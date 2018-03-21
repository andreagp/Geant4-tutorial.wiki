Welcome to the Geant4-tutorial wiki!

Before starting:
* Install Geant4: http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/InstallationGuide/html/
* Install git: https://gist.github.com/derhuerst/1b15ff4652a867391f03
* Create an account in github: https://github.com

Do not forget to setup up Geant4 environment: 

http://geant4.web.cern.ch/geant4/UserDocumentation/UsersGuides/InstallationGuide/html/postinstall.html

A quick check is to print the environment path in a terminal using:
`echo $G4ENSDFSTATEDATA`, you should be able to see the relative path of that folder and with `ls $G4ENSDFSTATEDATA` you should be able to see a list of what's inside that folder, such as a README file, etc... if the output is empty, **the environment is not configured correctly.****the environment is not configured correclty**

I personally configure Geant4 in .bashrc file so I don't need to remember to configure it eveytime. Also I can easily switch between version easily:
In your home directory, open .bashrc file and add:


