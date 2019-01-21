
A Groovy-based build system that uses Ant tasks, but no XML.

* javaworld - https://www.javaworld.com/article/2077831/open-source-tools/groovy-power-automated-builds-with-gant.html
* IBM - https://www.ibm.com/developerworks/java/tutorials/j-gant/j-gant-pdf.pdf
 
# installation
0. using windows installer
* groovy-2.4.3-installer.exe
1. install groovy
* download groovy , unzip, 
* add bin directory to the path, 
* create GROOVY_HOME that points to the groovy path

2. install Gant
* download and unzip
* run install.groovy - copy 3 jar(gant, ivy, maven-ant) in the lib and 2 script to GROOVY_HOME



# basic concept
* project - for one buildfile: name, descriptioon, default target, base directory
* target - a set of tasks, depends
* task - attributes/command argument, name
* property - property task or a separate property file, immutable

# Gant basics
1. Gant script - 
* is a Groovy script contains target definitions
* calls to a predefined AntBuilder
* operations on some other predefined objects

2. Gant target
```
target (TargetName : 'Target description'){
    //depends
   depends (anotherTarget) // this statement may also be placed elsewhere in the closure code
}
// define default target
target ('default' , 'The default target.') {aTarget ( )}
// short cut
setdefault (aTarget)

```

3. default build file name is build.gant

# Gant vs ant
* define Gant properties in build.properties, access them as Groovy variables
* ant property <-> Groovy vairable
* ant target <-> Gant target
* ant task <-> method of the AntBuilder instance that is predefined in Gant
* ant task XML attributes <-> method parameters
* ant task embedded elemtns <-> Groovy closure {}
* ant attribute value  debug="true" <-> debug: true