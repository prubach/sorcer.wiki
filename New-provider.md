## Prerequisites
* [Java 1.6 (Oracle/Sun)](http://www.oracle.com/technetwork/java/javase/downloads/jdk6downloads-1902814.html) (Please do not use any other version or provider)
* [Maven 3.0](http://maven.apache.org/download.cgi)
* IDE (any will do, but wi'll be using [IntelliJ Idea](http://www.jetbrains.com/idea/download/index.html))

## Required system properties
JAVA_HOME - your java installation directory
M2_HOME - your maven installation directory
SORCER_HOME - your sorcer installation directory
## Configuring Maven
Make sure you have .m2/settings.xml file in your home directory containing this fragment:
```xml
<settings xmlns="http://maven.apache.org/settings/1.0.0"
		  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
	<profiles>
		<profile>
			<id>hashnot</id>
			<repositories>
				<repository>
					<id>hashnot</id>
					<url>http://mvn.hashnot.com/content/groups/public</url>
					<releases>
						<enabled>true</enabled>
					</releases>
					<snapshots>
						<enabled>true</enabled>
					</snapshots>
				</repository>
			</repositories>
			<pluginRepositories>
				<pluginRepository>
					<id>hashnot</id>
					<url>http://mvn.hashnot.com/content/groups/public</url>
					<releases>
						<enabled>true</enabled>
					</releases>
					<snapshots>
						<enabled>true</enabled>
					</snapshots>
				</pluginRepository>
			</pluginRepositories>
		</profile>
	</profiles>
</settings>
```

## Creating new project