Royale releases will consist of the bundling of all 3 repos (royale-compiler, royale-typedefs, royale-asjs) into a single source artifact, as well as convenience binaries of Maven artifacts, NPM artifacts and IDE-compatible artifacts.

The release manager must be able to run Maven and Ant and have an Adobe AIR SDK and Adobe Flash SDK (playerglobal.swc and Flash Projector Content Debugger) installed, and environment variables set up.

* AIR_HOME
* PLAYERGLOBAL_HOME
* FLASHPLAYER_DEBUGGER

Maven release steps use the Maven release plugin which uses SSH instead of HTTPS to connect to Git.  So you must first follow the steps for their OS even though you have 2FA set up for regular GitHub work:

* [Windows](http://help.github.com/msysgit-key-setup/)
* [Mac OSX](http://help.github.com/mac-git-installation/)

It appears that Maven will do its work without updating the local working copy.  So doing a "git pull" after the Maven steps is advised.  For example, Maven pushed changes and a new branch to the remote, but my local working copy still said I had changes to commit.

## Canceling an RC

To cancel an RC and generate a new RC, you have to revert certain changes that Maven made to the release branch.  I have not tried the Maven Release Plugin's rollback capability because the documentation implies it would only work before you use the "perform" step.

If the plan is to accept some changes to the release branch and create a new RC, run "git checkout <release-branch>" to switch to the release branch and do a "git pull --rebase" to sync it up.  Then look at the log via "git log".  You should see some log entries.  One should say:

`[maven-release-plugin] prepare for next development iteration`

Another should be:

`[maven-release-plugin] prepare release org.apache.royale.<repo>-<release version>-rc<RC#>`

In the royale-asjs and royale-typedefs branches there may be a third:

`remove SNAPSHOT from compiler-build-tools versions`

Revert these entries via "git revert <hash of commit>"

Do the above for all 3 repos.  Then you can accept the changes to the release branch and run the "maven" step again.  Note that you should not merge the develop branch into the release branch because Maven has already updated the develop branch to the next release version.

Next, go find the staging repository for Royale in the [Apache Nexus](https://repository.apache.org/#stagingRepositories). In the left navigator choose "Staging Repositories", find "orgapacheroyale" in the top right list, select the checkbox, and click on the "Drop" button.  Wait a few seconds then refresh the page and it should be gone.

## Fixing an RC

Some times, during the creation of an RC, you'll see something you want to change before you tell everyone to start examining the RC.  In order to use the "maven" step again, you will have to undo things as described in "Canceling an RC", but also remove any tags in Git that the "maven" step created.   Make sure the repos are synced up and then on each of the 3 repos do "git tag" to list the tags.  Look for the tag for that RC.  It will look like "org.apache.royale.compiler-0.9.0-rc2" (or 'typedefs' or 'framework' instead of 'compiler').  Delete the tag locally with "git tag -d <tag name>" then delete the tag remotely with "git push origin :refs/tags/<tag name>" (for example:  "git push origin :refs/tags/org.apache.royale.compiler-0.9.0-rc2").

## Using Windows

I was unable to use the command prompt in Windows to create a release candidate.  Instead, I had to use GitBash.  I did not try Cygwin yet.  I had to use GitBash in order to follow the instructions for setting up SSH to GitHub.  Here's the [link](https://help.github.com/articles/checking-for-existing-ssh-keys/).  Note the part about setting up a key-agent [here](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/#adding-your-ssh-key-to-the-ssh-agent).  That was the part I could not figure out using Command Prompt.

However, even though I was using GPG4Win to sign Flex releases, GitBash seemed to run its own gpg with a different keystore, so signing failed.  I had to export my keys with GPG4Win and import them in GitBash's GPG.  Use GitBash to verify if your key is in the keystore via:
`gpg --list-keys`

and

`gpg --list-secret-keys`

For me, it was empty in GitBash but GPG4Win listed my keys.  I found mykey ID (looks like an 8 digit hexadecimal number) and used that as described below.  Per [this link,](https://unix.stackexchange.com/questions/184947/how-to-import-secret-gpg-key-copied-from-one-machine-to-another) I was able to use something like this in GPG4Win:

`gpg --export ${ID} > public.key`
`gpg --export-secret-key ${ID} > private.key`

And then import in GitBash via:

`gpg --import > public.key`
`gpg --import > private.key`




