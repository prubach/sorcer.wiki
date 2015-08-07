# Hand on SORCER





## Info

(our) Directory structure:

## Prerequisite

    bash-4.1$ pwd
     /local/sorcer
    bash-4.1$ ls -la
     designer
     DEV
     NetBeansProjects
     sorcer-com -> /local/sorcer/sorcer-com-5.3.4
     sorcer-com-5.3.4 -> /local/sorcer/DEV/distributions/sorcer-modeling-2.5.4
     support

    bash-4.1$ pwd
     /local/sorcer/DEV/mstc-engineering-open
    
environment:
    source ./support/supportEnv.sh

test:
in: /local/sorcer/DEV/mstc-engineering-open
should be owned by You, or copy to: /local/sorcer/DEV/mstc-engineering-open_USER

     $ gradle clean install
     $ cd ./sbin
     $ gr gen
     $ gradle tasks
     $ gradle startSorcer
or

    $ gr sS
    
to terminate

    $ gr tS
    
or

    $ gradle terminateSorcer

## Starting preparing ESAV (demo model)

start air-vehicle provider:

     $ cd /local/sorcer/DEV/mstc-engineering-open/apps/av/provider
     $ gr startme

start esav-model:

     $ cd /local/sorcer/DEV/mstc-engineering-open/products/esav-mdl
     $ gr startme


Start Web Console (localhost:8080)
     $ cd local/sorcer/DEV/tools
     $ gr runReq


Or/and use CLI tool
     $ cd /local/sorcer/DEV/mstc-engineering-open/sbin
     bash-4.1$ ./scu -lp
     Service Shell-$USER
     Exert Monitor-$USER
     Almanac-$USER
     Engineering-Esav-Demo-Model-$USER
     Rendezvous-$USER
     Database Storage-$USER
     Engineering-AirVehicle-$USER
     Cataloger-$USER

     bash-4.1$ ./smc -prv Engineering-Esav-Demo-Model-$USER -pm
     design vars
     ===========
     ^    maxChamberWingV                 = 0.0
     ^    camberLocationWingV             = 0.0
     ...
     


#Rosen-Suzuki model
     $ cd /local/sorcer/DEV/mstc-engineering-open/apps/rosensuzuki/requestor
     $ gr startOptiModel

## Creating first own provider
1. run NTL Designer 
2. File -> new project -> Sorcer Provider -> Customizable Sorcer provider
3. Project Name and ArtifactID - name of the provider, should not contain "-"
4. (Jython project was usedin this tutorial)
5. Test if everything is ok, click on topmost project -> build

Now you have:

    ls ~/NetbeansProjects/YOURPNAME
    YOURPNAME-api  
    YOURPNAME-dl
    YOURPNAME-req
    pom.xml
    YOURPNAME-cfg
    YOURPNAME-prv
    YOURPNAME-sui
    README.txt



try running 

    $sorcer-boot :YOURPNAME-cfg


## Using provider

