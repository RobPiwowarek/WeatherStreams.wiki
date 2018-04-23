# Środowisko developerskie

## Ubuntu
### instalacja scali
$ sudo apt-get install scala

### instalacja SBT
$ echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list <br/>
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823 <br/>
$ sudo apt-get update <br/>
$ sudo apt-get install sbt <br/>

### add sbt eclipse plugin
file: PROJECT_DIR/project/plugins.sbt <br/>
value: addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "5.2.4")

### create eclipse project
$ sbt eclipse

Import Existing Projects into Workspace

### Eclipse
instalacja Scala IDE z Eclipse marketspace

### Nexus  
~/.sbt/repositories    
```
[repositories]
  local
  my-maven-proxy-releases: http://localhost:8081/repository/weatherstreams-group/

```
