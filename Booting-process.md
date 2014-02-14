1. ForkingLauncher    <------- API calls
    1. override system properties and environment variables
    1. setup classpath
    1. install shutdown hook
    1. start Sorcer in a new process
1. Sorcer (main/cli)    <------- script/system exec
    1. check system property sorcer.home
    1. parse options
    1. ensure logging properties
    1. decide forking/direct
        * check environment
        * check classpath
    1. ensure security properties
    1. install security manager
    1. if direct
         1. install logging (jul-to-slf4j, rio-logging)
         1. start SorcerLauncher
    1. if fork
         1. start ForkingLauncher -Mforce-direct
1. SorcerLauncher    <------- API calls
    1. install shutdown hook
    1. override RIO_HOME, SORCER_HOME, SORCER_EXT
    1. install
    1. read profile
    1. create and start ServiceStarter

Profiles
========

Profile is a [sorcer.launcher.Profile](/sorcersoft/sorcer/blob/HEAD/sos/sos-launch/sorcer-launcher-base/src/main/java/sorcer/launcher/Profile.java) object serialized with java.beans.XMLEncoder.

Profile is a commonly used list of boot configurations (*config, *opstring or *groovy) and a list of Rio operation strings passed to Rio Monitor.
Profile can be specified as a path or a name of one of built-in profiles:
<dl>
<dt>sorcer</dt>
<dd>River and SORCER services</dd>
<dt>rio</dt>
<dd>River and Rio service. SORCER services started by Rio Monitor</dd>
<dt>mix</dt>
<dd>River, SORCER and Rio services with no services started by Rio Monitor</dd>
</dl>

Alternatively the list of boot configuration files can be passed as sorcer-boot parameters and operational strings for the Rio Monitor can be passed as an environment variable
```
    JAVA_OPTS="-Dsorcer.rio.monitor.initialOpStrings=<list of files separated with : on UNIX or ; on Windows>"
