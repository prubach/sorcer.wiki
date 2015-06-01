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
     OLD
     sorcer-com -> /local/sorcer/sorcer-com-5.2.0
     sorcer-com-5.2.0 -> /local/sorcer/DEV/sorcersoft.com/distribution-com/build/sorcer-com-5.2.0
     support

    bash-4.1$ pwd
     /local/sorcer
    
environment:
    ./support/supportEnv.sh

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
     




## Creating first own provider
1. run NTL Designer 
2. **do not install updates to NTL Designer**
3. File -> new project -> Sorcer Provider -> Customizable Sorcer provider
4. Project Name and ArtifactID - name of the provider, should not contain "-"
5. (Jython project was usedin this tutorial)
6. Test if everything is ok, click on topmost project -> build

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

