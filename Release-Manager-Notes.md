Royale releases will consist of the bundling of all 3 repos (royale-compiler, royale-typedefs, royale-asjs) into a single source artifact, as well as convenience binaries of Maven artifacts, NPM artifacts and IDE-compatible artifacts.

The release manager must be able to run Maven and Ant and have an Adobe AIR SDK and Adobe Flash SDK (playerglobal.swc and Flash Projector Content Debugger) installed, and environment variables set up.

* AIR_HOME
* PLAYERGLOBAL_HOME
* FLASHPLAYER_DEBUGGER

Maven release steps use the Maven release plugin which uses SSH instead of HTTPS to connect to Git.  So you must first follow the steps for their OS even though you have 2FA set up for regular GitHub work:

* [Windows](http://help.github.com/msysgit-key-setup/)
* [Mac OSX](http://help.github.com/mac-git-installation/)

It appears that Maven will do its work without updating the local working copy.  So doing a "git pull" after the Maven steps is advised.  For example, Maven pushed changes and a new branch to the remote, but my local working copy still said I had changes to commit.