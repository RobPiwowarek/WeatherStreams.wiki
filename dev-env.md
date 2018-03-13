# Środowisko developerskie

## Ubuntu
### instalacja scali
$ sudo apt-get istall scala

### instalacja SBT
$ echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
$ sudo apt-get update
$ sudo apt-get install sbt

### add sbt eclipse plugin
file: PROJECT_DIR/project/plugins.sbt
value: addSbtPlugin("com.typesafe.sbteclipse" % "sbteclipse-plugin" % "5.2.4")

### create eclipse project
$ sbt eclipse

Import Existing Projects into Workspace

### Eclipse
instalacja Scala IDE z Eclipse marketspace