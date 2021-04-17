The token:
* `$releaseversion` represents the current release.
* `$rc` represents the current release candidate number.
* 'mavenfoldernumber' represents the name of the staging repo folder on https://repository.apache.org 

1. Determine if compiler-jburg-types or compiler-build-tools needs to be released.  If not skip to step 15.
1. In royale-compiler/compiler-jburg-types and/or compiler-build-tools, run `mvn release:prepare -Dtag=org.apache.royale.compiler-build-tools-$releaseversion-rc$rc`
1. Then run: `mvn release:perform`
1. Using SVN, clone https://dist.apache.org/repos/dist/dev/royale
1. create a compiler-build-tools/$releaseversion/$rc and/or compiler-jburg-types/$releaseversion/$rc folder
1. Log into https://repository.apache.org/#stagingRepositories. Find the repository which was just created and click the "Close" button at the top of the screen. This will make the artifacts available for download.
1. Copy the files source package and jar and checksum and signature files from the staging repo to that folder.  The URLs to download will look like: https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/compiler/compiler-build-tools/$releaseversion/compiler-build-tools-$releaseversion-source-release.zip
1. Add the ApproveXXX.xml file from the repo.
1. Commit the files.
1. Send an email with the subject [DISCUSS] Discuss Release Apache Royale Compiler Build Tools (note that the word Discuss is both in brackets and outside of brackets so that Gmail and other email clients separate the threads).
1. Send an email with the subject [VOTE] Release Apache Royale Compiler Build Tools.
1. When the vote passes:  Hit the "release" button at https://repository.apache.org
1. Run `svn mv dev/royale/compiler-build-tools/$releaseversion$rc release/royale/compiler-build-tools/$releaseversion`
1. Commit 'svn commit`.
1. In royale-compiler run `mvn -P option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
1. `git checkout release/$releaseversion`
1. `mvn -P option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.compiler-$releaseversion-rc$rc`
1. `mvn release:perform`
1. In royale-typedefs run `mvn -P option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
1. `git checkout release/$releaseversion`
1. `mvn -P option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.typedefs-$releaseversion-rc$rc`
1. `mvn release:perform`
1. In royale-asjs run `mvn -P with-distribution,with-examples,with-manualtests,option-with-swf release:branch -DautoVersionSubmodules=true -DbranchName=release/$releaseversion`
1. `git checkout release/$releaseversion`
1. `mvn -P with-distribution,with-examples,with-manualtests,option-with-swf release:prepare -DautoVersionSubmodules=true -Dtag=org.apache.royale.asjs-$releaseversion-rc$rc`
1. `mvn release:perform`
1. Download the royale-compiler source package from: https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/compiler/royale-compiler-parent/$releaseversion/royale-compiler-parent-$releaseversion-source-release.zip
1. Unzip into a royale-compiler folder
1. Download the royale-typedefs source package from:
https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/typedefs/royale-typedefs-parent/$releaseversion/royale-typedefs-parent-$releaseversion-source-release.zip
1. Unzip into a royale-typedefs folder
1. Download the royale-asjs source package from:
https://repository.apache.org/service/local/repositories/orgapacheroyale-$mavenfoldernumber/content/org/apache/royale/framework/royale-framework-parent/$releaseversion/royale-framework-parent-$releaseversion-source-release.zip
1. Unzip into a royale-asjs folder
1. In the royale-asjs folder `ant release`
1. Using SVN, clone or update https://dist.apache.org/repos/dist/dev/royale
1. create a $releaseversion/$rc folder
1. Copy the royale-asjs/out folder
1. Copy the Readme
1. Copy the ApproveRoyale.xml file
1. Commit
1. Send an email with the subject [DISCUSS] Discuss Release Apache Royale $releaseversion RC$rc (note that the word Discuss is both in brackets and outside of brackets so that Gmail and other email clients separate the threads).
1. Send an email with the subject [VOTE] Release Apache Royale $releaseversion RC$rc.
1. When the vote passes:  Hit the "release" button at https://repository.apache.org
1. Run `svn mv dev/royale/$releaseversion/rc release/royale/$releaseversion`
1. Commit 'svn commit`.
1. In royale-compiler: `git checkout release/$releaseversion`
1. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
1. 'git push --tags'
1. In royale-typedefs: `git checkout release/$releaseversion`
1. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
1. 'git push --tags'
1. In royale-asjs: `git checkout release/$releaseversion`
1. 'git tag -a apache-royale-$releaseversion -m "Official release of apache-royale-$releaseversion"
1. 'git push --tags'
1. In royale-compiler: `git checkout master`
1. `git pull --rebase`
1. `git merge apache-royale-$releaseversion`
1. `git push --all`
1. In royale-typedefs: `git checkout master`
1. `git pull --rebase`
1. `git merge apache-royale-$releaseversion`
1. `git push --all`
1. In royale-asjs: `git checkout master`
1. `git pull --rebase`
1. `git merge apache-royale-$releaseversion`
1. `git push --all`
1. Still in royale-asjs: `git checkout release/$releaseversion`
1. `cd npm\release-scripts`
1. `npm install`
1. `node publish.js --type=js-only --pathToTarball=$svnreleasefolder/royale/$releaseversion/binaries/apache-royale-$releaseversion-bin-js.tar.gz --username=apache-royale-owner --password=<password from private@`
1. `node publish.js --type=js-swf --pathToTarball=$svnreleasefolder/royale/$releaseversion/binaries/apache-royale-$releaseversion-bin-js-swf.tar.gz --username=apache-royale-owner --password=<password from private@`
1. Still in royale-asjs: update versions in build.properties to expected next release version
1. Update versions in package.json
1. Update versions in npm/js-only/package.json
1. Update versions in npm/js-swf/package.json
1. Replace version number in royale/CordovaCameraExample/CordovaCameraExample-app.xml
1. Replace version number in royale/DesktopMap/DesktopMap-app.xml
1. Replace version number in royale/MapSearch/MapSearch-app.xml
1. Replace version number in royale/MobileMap/MobileMap-app.xml
1. Replace version number in royale/MobileStocks/MobileStocks-app.xml
1. Replace version number in royale/StorageExample/StorageExample-app.xml
1. Update version number in -swf-debugfile-alias=/org/apache/royale/$releaseversion in pom.xml
1. Check the version for royale.compiler.version in pom.xml is to $nextreleaseversion-SNAPSHOT
1. Check the version for royale.typedefs.version in pom.xml is to $nextreleaseversion-SNAPSHOT
1. Check the version for royale.framework.version in archetypes/pom.xml is to $nextreleaseversion-SNAPSHOT
1. Check the version for royale.framework.version in examples/pom.xml is to $nextreleaseversion-SNAPSHOT
1. Check the version for royale.framework.version in manualtests/pom.xml is to $nextreleaseversion-SNAPSHOT
1. `git add .`
1. `git commit -m "update version to $newreleaseversion"`
1. In royale-compiler: update versions in build.properties to expected next release version
1. `git add .`
1. `git commit -m "update version to $newreleaseversion"`
1. In royale-typedefs: update versions in build.properties to expected next release version
1. Check the version for royale.compiler.version in pom.xml is to $nextreleaseversion-SNAPSHOT
1. `git add .`
1. `git commit -m "update version to $newreleaseversion"`
1. In royale-asjs: `git checkout develop`
1. `git pull --rebase`
1. `git merge release/$releaseversion`
1. `git push --all`
1. In royale-typedefs: `git checkout develop`
1. `git pull --rebase`
1. `git merge release/$releaseversion`
1. `git push --all`
1. In royale-typedefs: `git checkout develop`
1. `git pull --rebase`
1. `git merge release/$releaseversion`
1. `git push --all`



