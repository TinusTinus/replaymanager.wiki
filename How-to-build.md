This page describes how to build the Replay Manager.

# Prerequisites

* [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) version 7 update 6 or later;
* [Maven](http://maven.apache.org/) version 3 (or 2);
* [Git](http://git-scm.com/downloads).

# How to build

To build the Replay Manager, perform the following steps:

* make sure the environment variable `JAVA_HOME` points to the installed JDK, so Maven uses this JDK to build;
* clone the replay manager repository;
* download the following files (this is unfortunately necessary because these are not available in the public Xuggler Maven repository):
  * http://xuggle.googlecode.com/svn/trunk/repo/share/java/xuggle/xuggle-xuggler/5.4/xuggle-xuggler-arch-x86_64-w64-mingw32.jar
  * http://xuggle.googlecode.com/svn/trunk/repo/share/java/xuggle/xuggle-xuggler/5.4/xuggle-xuggler-arch-i686-w64-mingw32.jar
  * http://xuggle.googlecode.com/svn/trunk/repo/share/java/xuggle/xuggle-xuggler/5.4/xuggle-xuggler-arch-i686-pc-linux-gnu.jar
  * http://xuggle.googlecode.com/svn/trunk/repo/share/java/xuggle/xuggle-xuggler/5.4/xuggle-xuggler-arch-x86_64-pc-linux-gnu.jar
  * http://xuggle.googlecode.com/svn/trunk/repo/share/java/xuggle/xuggle-xuggler/5.4/xuggle-xuggler-noarch-5.4.jar
* install the downloaded files into your local Maven repository using the following commands:
```noformat
mvn install:install-file -Dfile=xuggle-xuggler-arch-x86_64-w64-mingw32.jar -DgroupId=xuggle -DartifactId=xuggle-xuggler-arch-x86_64-w64-mingw32 -Dversion=5.4 -Dpackaging=jar
mvn install:install-file -Dfile=xuggle-xuggler-arch-i686-w64-mingw32.jar -DgroupId=xuggle -DartifactId=xuggle-xuggler-arch-i686-w64-mingw32 -Dversion=5.4 -Dpackaging=jar
mvn install:install-file -Dfile=xuggle-xuggler-arch-i686-pc-linux-gnu.jar -DgroupId=xuggle -DartifactId=xuggle-xuggler-arch-i686-pc-linux-gnu -Dversion=5.4 -Dpackaging=jar
mvn install:install-file -Dfile=xuggle-xuggler-arch-x86_64-pc-linux-gnu.jar -DgroupId=xuggle -DartifactId=xuggle-xuggler-arch-x86_64-pc-linux-gnu -Dversion=5.4 -Dpackaging=jar
mvn install:install-file -Dfile=xuggle-xuggler-noarch-5.4.jar -DgroupId=xuggle -DartifactId=xuggle-xuggler-noarch -Dversion=5.4 -Dpackaging=jar
```
* if you're not using Windows:
  * make sure [Tesseract](http://code.google.com/p/tesseract-ocr/) is installed on your system;
  * open `umvc3replayanalyser/src/test/resources/configuration.properties`;
  * edit the value of `tesseract-executable-path` and point it to the Tesseract executable on your system;
* run the following command in the `umvc3replayanalyser-parent` directory:
  * `mvn clean package`
* if all goes well Maven will report: `BUILD SUCCESSFUL`;
* open `umvc3replayanalyser-assembly/target`; this directory now contains the following files:
  * `replaymanager-1.0-SNAPSHOT-linux-x64.tar.gz` (Replay Manager for 64-bit Linux);
  * `replaymanager-1.0-SNAPSHOT-linux-x86.tar.gz` (Replay Manager for 32-bit Linux);
  * `replaymanager-1.0-SNAPSHOT-windows-x64.zip` (Replay Manager for 64-bit Windows);
  * `replaymanager-1.0-SNAPSHOT-windows-x86.zip` (Replay Manager for 32-bit Windows).