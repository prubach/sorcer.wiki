1. ForkingLauncher    <------- API calls
    1. check environment
    1. set properties like
        * security
        * logging
1. Sorcer cli    <------- script/system exec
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
1. SorcerLauncher    <------- API calls
    1. install
    1. ServiceStarter