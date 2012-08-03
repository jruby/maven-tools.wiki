ts allows to declare jar dependencies of a project. it follows DSL of Gemfile but (currently) it is not a DSL and file with declarations.

## adding a maven repository ##

the maven central is default repostory and is always there. adding another repository use following decalration

    repository :first, "http://example.com/repo"
    source 'second', "http://example.org/repo"
    source "http://example.org/repo/3"
	
the first **name** option is only used for debug and can be omitted safely.
	
## jar/pom dependencies ##

a pom dependency is not associated with a jar file but has dependencies to other poms or jars. 

dependencies can be declared either in **Jarfile**

    jar 'org.slf4j:slf4j-simple', '> 1.6.2', '< 1.7.0'
    jar 'org.sonatype.aether:aether-api', '1.13'

for possible versioin declaration see [Versions](https://github.com/torquebox/maven-tools/wiki/Versions)
