The token:
* `$releaseversion` represents the current release.
* `$rc` represents the current release candidate number.
* 'mavenfoldernumber' represents the name of the staging repo folder on https://repository.apache.org 

1. Determine if compiler-jburg-types or compiler-build-tools needs to be released.  If not skip to step 14.
2. In royale-compiler/compiler-jburg-types and/or compiler-build-tools, run `mvn release:prepare -Dtag=org.apache.royale.compiler-build-tools-$releaseversion-rc$rc`
3. Then run: `mvn release:perform`
4. Using SVN, clone https://dist.apache.org/repos/dist/dev/royale
5. create a compiler-build-tools and/or compiler-jburg-types folder
6. Copy the files source package and jar and checksum and signature files from the staging repo to that folder
7. Add the ApproveXXX.xml file from the repo.
8. Commit the files.
9. Send an email with the subject [DISCUSS] Discuss Release Apache Royale Compiler Build Tools (note that the word Discuss is both in brackets and outside of brackets so that Gmail and other email clients separate the threads).
10. Send an email with the subject [VOTE] Release Apache Royale Compiler Build Tools.
11. When the vote passes:  Hit the "release" button at https://repository.apache.org
12. Run `svn mv dev/royale/compiler-build-tools release/royale`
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


