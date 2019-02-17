
ant - another neat tool
# reference 
* macrodef -  https://devblogspot.wordpress.com/
* ant os-specific - https://stackoverflow.com/questions/4520572/different-targets-on-different-os-with-ant
* Object-Oriented Ant Scripts for the Enterprise - https://www.oracle.com/technetwork/server-storage/ts-4166-159429.pdf
## best practice
* ant samples - https://wiki.apache.org/ant/AntSampleFiles


## ant scripting
* jython and groovy for ant script - http://www.pycs.net/users/0000177/stories/11.html

* extending ant - http://people.apache.org/~stevel/slides/extending_ant.pdf
* scripting ant with jython and javascript - https://javaranch.com/journal/2003/12/ScriptingAnt.html
* jython and ant - http://johnfsoddssodds.blogspot.com/2011/05/apache-ant-scripting-and-jython.html


# intro to ant
* 
1. compiling
1. file management
1. jar war ear
1. cvs
1. junit testing
1. email
1. log
1. deploy ftp

## install
1. install JDK and set JAVA_HOME
1. ANT_HOME -  setx ANT_HOME C:\myProgram\apache-ant-1.9.13 /m
1. path - setx PATH "%ANT_HOME%\bin;%PATH% /m


## command  line 
ant -version


## build.xml
* project - name, basedir, default
* target - name, description, depends, 
* property - name , value 
* ${name}
* mkdir - dir
* delete - dir
* javac - srcdir, destdir
* jar - destfile, basedir, manifest

# antunit
Tests are specified via ResourceCollections.
All targets whose name starts with "test" (but not if the name is "test" exactly) are considered test cases.(setUp, tearDown,suiteSetUp, suiteTearDown )
Each test target is run in a fresh Ant project
So in a build file with targets setUp, tearDown, test1 and test2, antunit will run two Ant builds. One will run the targets setUp, test1 and tearDown (in that order), the other one will run setUp, test2 and tearDown. 

## AntUnitListeners

## LogCapturer 

