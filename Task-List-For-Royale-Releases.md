The token:
* `$releaseversion` represents the current release.
* `$rc` represents the current release candidate number.
* 'mavenfoldernumber' represents the name of the staging repo folder on https://repository.apache.org 

1. Determine if compiler-jburg-types or compiler-build-tools needs to be released.  If not skip to step 14.
2. In royale-compiler/compiler-jburg-types and/or compiler-build-tools, run `mvn release:prepare -Dtag=org.apache.royale.compiler-build-tools-$releaseversion-rc$rc`
3. Then run: `mvn release:perform`
4. Using SVN, clone https://dist.apache.org/repos/dist/dev/royale
5. create a compiler-build-tools/$releaseversion/$rc and/or compiler-jburg-types/$releaseversion/$rc folder
6. Copy the files source package and jar and checksum and signature files from the staging repo to that folder.  The URLs to download will look like: https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/compiler/compiler-build-tools/$releaseversion/compiler-build-tools-$releaseversion-source-release.zip
7. Add the ApproveXXX.xml file from the repo.
8. Commit the files.
9. Send an email with the subject [DISCUSS] Discuss Release Apache Royale Compiler Build Tools (note that the word Discuss is both in brackets and outside of brackets so that Gmail and other email clients separate the threads).
10. Send an email with the subject [VOTE] Release Apache Royale Compiler Build Tools.
11. When the vote passes:  Hit the "release" button at https://repository.apache.org
12. Run `svn mv dev/royale/compiler-build-tools/$releaseversion$rc release/royale/compiler-build-tools/$releaseversion`
13. Commit 'svn commit`.
14. In royale-compiler run `mvn -P option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
15. `git checkout release/$releaseversion`
16. `mvn -P option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.compiler-$releaseversion-rc$rc`
17. `mvn release:perform`
18. In royale-typedefs run `mvn -P option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
19. `git checkout release/$releaseversion`
20. `mvn -P option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.typedefs-$releaseversion-rc$rc`
21. `mvn release:perform`
22. In royale-asjs run `mvn -P with-distribution,with-examples,with-manualtests,option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
23. `git checkout release/$releaseversion`
24. `mvn -P with-distribution,with-examples,with-manualtests,option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.asjs-$releaseversion-rc$rc`
25. `mvn release:perform`
26. Download the royale-compiler source package from: https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/compiler/royale-compiler-parent/$releaseversion/royale-compiler-parent-$releaseversion-source-release.zip
27. Unzip into a royale-compiler folder
28. Download the royale-typedefs source package from:
https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/typedefs/royale-typedefs-parent/$releaseversion/royale-typedefs-parent-$releaseversion-source-release.zip
29. Unzip into a royale-typedefs folder
30. Download the royale-asjs source package from:
https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/framework/royale-framework-parent/$releaseversion/royale-framework-parent-$releaseversion-source-release.zip
31. Unzip into a royale-asjs folder
32. In the royale-asjs folder `ant release`
33. Using SVN, clone or update https://dist.apache.org/repos/dist/dev/royale
34. create a $releaseversion/$rc folder
35. Copy the royale-asjs/out folder
36. Copy the Readme
37. Copy the ApproveRoyale.xml file
38. Commit
39. Send an email with the subject [DISCUSS] Discuss Release Apache Royale $releaseversion RC$rc (note that the word Discuss is both in brackets and outside of brackets so that Gmail and other email clients separate the threads).
40. Send an email with the subject [VOTE] Release Apache Royale $releaseversion RC$rc.
41. When the vote passes:  Hit the "release" button at https://repository.apache.org
42. Run `svn mv dev/royale/$releaseversion/rc release/royale/$releaseversion`
43. Commit 'svn commit`.
44. In royale-compiler: `git checkout release/$releaseversion`
45. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
46. 'git push --tags'
47. In royale-typedefs: `git checkout release/$releaseversion`
48. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
49. 'git push --tags'
50. In royale-asjs: `git checkout release/$releaseversion`
51. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
52. 'git push --tags'
53. In royale-compiler: `git checkout master`
54. `git pull --rebase`
55. `git merge apache-royale-$releaseversion`
56. `git push --all`
57. In royale-typedefs: `git checkout master`
58. `git pull --rebase`
59. `git merge apache-royale-$releaseversion`
60. `git push --all`
61. In royale-asjs: `git checkout master`
62. `git pull --rebase`
63. `git merge apache-royale-$releaseversion`
64. `git push --all`
65. Still in royale-asjs: `git checkout release/$releaseversion`
66. `cd npm\release-scripts`
67. `npm install`
68. `node publish.js --type=js-only --pathToTarball=$svnreleasefolder/royale/$releaseversion/binaries/apache-royale-$releaseversion-bin-js.tar.gz --username=apache-royale-owner --password=<password from private@`
69. `node publish.js --type=js-swf --pathToTarball=$svnreleasefolder/royale/$releaseversion/binaries/apache-royale-$releaseversion-bin-js-swf.tar.gz --username=apache-royale-owner --password=<password from private@`
70. Still in royale-asjs: update versions in build.properties to expected next release version
71. Update versions in package.json
72. Update versions in npm/js-only/package.json
73. Update versions in npm/js-swf/package.json
74. Replace version number in royale/CordovaCameraExample/CordovaCameraExample-app.xml
75. Replace version number in royale/DesktopMap/DesktopMap-app.xml
76. Replace version number in royale/MapSearch/MapSearch-app.xml
77. Replace version number in royale/MobileMap/MobileMap-app.xml
78. Replace version number in royale/MobileStocks/MobileStocks-app.xml
79. Replace version number in royale/StorageExample/StorageExample-app.xml
80. Update version number in -swf-debugfile-alias=/org/apache/royale/$releaseversion in pom.xml
81. Check the version for royale.compiler.version in pom.xml is to $nextreleaseversion-SNAPSHOT
82. Check the version for royale.typedefs.version in pom.xml is to $nextreleaseversion-SNAPSHOT
83. Check the version for royale.framework.version in archetypes/pom.xml is to $nextreleaseversion-SNAPSHOT
84. Check the version for royale.framework.version in examples/pom.xml is to $nextreleaseversion-SNAPSHOT
85. Check the version for royale.framework.version in manualtests/pom.xml is to $nextreleaseversion-SNAPSHOT
86. `git add .`
87. `git commit -m "update version to $newreleaseversion"`
88. In royale-compiler: update versions in build.properties to expected next release version
89. `git add .`
90. `git commit -m "update version to $newreleaseversion"`
91. In royale-typedefs: update versions in build.properties to expected next release version
92. Check the version for royale.compiler.version in pom.xml is to $nextreleaseversion-SNAPSHOT
93. `git add .`
94. `git commit -m "update version to $newreleaseversion"`
95. In royale-asjs: `git checkout develop`
96. `git pull --rebase`
97. `git merge release/$releaseversion`
98. `git push --all`
99. In royale-typedefs: `git checkout develop`
100. `git pull --rebase`
101. `git merge release/$releaseversion`
102. `git push --all`
103. In royale-typedefs: `git checkout develop`
104. `git pull --rebase`
105. `git merge release/$releaseversion`
106. `git push --all`



