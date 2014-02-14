1. ForkingLauncher    <------- API calls
    1. override system properties and environment variables
    1. setup classpath
    1. start Sorcer in a new process
1. Sorcer (main/cli)    <------- script/system exec
    1. check system property sorcer.home
    1. parse options
    1. ensure logging properties
    1. decide forking/direct
        * check environment
        * check classpath
    1. install shutdown hook
    1. ensure security properties
    1. install security manager
    1. if direct
         1. install logging (jul-to-slf4j, rio-logging)
         1. start SorcerLauncher
    1. if fork
         1. start ForkingLauncher -Mforce-direct
1. SorcerLauncher    <------- API calls
    1. override RIO_HOME, SORCER_HOME, SORCER_EXT
    1. install
    1. read profile
    1. create and start ServiceStarter