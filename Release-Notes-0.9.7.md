This document contains useful information for the release that was discovered after the RELEASE_NOTES file was finalized and packaged in the release.


Issues noted after release:
1. Building the examples with maven in the 0.9.7 release has an issue that needs correction in TourDeJewel module (pom.xml). To fix this you should manually make the following changes:<br/>

```
In the file:
royale-asjs/examples/jewel/TourDeJewel/pom.xml
i.   Change any references to '0.9.7-SNAPSHOT' to '0.9.7' (i.e. remove '-SNAPSHOT')
ii.  Save the changes in the pom.xml file
iii. You should now be able to build this example module (or all examples) with maven, using the -Pwith-examples profile
```

