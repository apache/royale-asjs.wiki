Volunteers can run a CI Server to provide nightly builds and help create releases.  This is an attempt to document the minimum configuration for a Royale CI Server.

The version numbers of most things don't matter.  The Java version might matter in that Royale produces "reproducible binary artifacts" and anyone else trying to reproduce those binaries must use the same version of Java.  Using a different version of Java is not guaranteed to result in the same binaries.

The Server must have:

* Git (currently 2.15)
* Java JDK (currently 1.8.0_201)
* JAVA_TOOL_OPTIONS -Xms384m -Xmx1g (as user environment vars, not system vars because Jenkins has its own JRE that won't like it)
* Adobe AIR SDK 4.0 (installed such that there is a C:\adobe\air\4.0\AdobeAIRSDK\air-sdk-description.xml).
* Adobe Flash SDK 11.7 (installed such that there is a C:\adobe\flash\11.7\playerglobal.swc)
* Adobe Flash Projector Debugger (installed such that there is a C:\adobe\flash\11.7\flashplayerdebugger.exe)
* Apache Ant 1.9.9 (installed such that there is a C:\apache\apache-ant-1.9.9\bin)
* Apache Maven 3.6.0 (installed such that there is a C:\apache\apache-maven-3.6.0\bin)
* Geckodriver 0.24.0 (installed such that there is a C:\geckodriver\geckodriver.exe)
* Google Closure Library (v20190929.0.0) (installed such that there is a C:\Google\Closure\Library\third_party)
* FireFox (currently 68)

There is an apacheroyaleci@gmail.com email account for mail from Jenkins CI.  The password is on the private@ list.

Before setting up jobs after Jenkins is installed:

* Check the Plugins configuration to make sure the Extended Email plugin is installed
* In the Tools Configuration, set up the paths to the JDK, Git, Ant, and Maven
* Set the environment variable GECKODRIVER_HOME to `C:\\geckodriver\\geckodriver.exe`
* Set the environment variable JAVA_TOOL_OPTIONS to `-Dfile.encoding=UTF-8 -Xms384m -Xmx2g`
