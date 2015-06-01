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
    $ gradle tasks
....
    $ gradle startSorcer
or
    $ gr sS

to terminate
    $ gr tS
or
    $ gradle terminateSorcer

if:

    bash-4.1$ sorcer-boot 
    [main] ERROR sorcer.util.IOUtils - File not writable: /local/sorcer/sorcer-com/logs
    Exception in thread "main" java.io.IOException: File not writable: /local/sorcer/sorcer-com/logs
	at sorcer.util.IOUtils.ensureFile(IOUtils.java:107)
	at sorcer.installer.Installer.isInstallRequired(Installer.java:82)
	at sorcer.installer.Installer.main(Installer.java:72)
    INFO Running SORCER without arguments; implying -Pmix
    ....

ensure write permission on:
    $SORCER_HOME/{logs,databases}


if :

    ERROR 12:06:55.355 [[[SORCER] Rendezvous-mdzikowski-init-1] SpcTkr-Rendezvous-mdzikowski-1]   
          sorcer.service.space.SpaceAccessor - Problem connecting to JavaSpace

then:
clean $SORCER_HOME/databases (you will lose all data of unfinished tasks/exertions)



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

