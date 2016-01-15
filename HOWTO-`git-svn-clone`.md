## HOWTO 'git svn clone'

The software was initially developed, using svn as versioning tool. In scope of the exercises of the course Protein Prediction II for Computer Scientists in October 2015, the svn repository was moved to github, checked for updates and inconsistencies and its documentation updated. In the following, all necessary steps to clone the svn repository to github are documented.

* search for correct svn repository (https://rostlab.org/owiki/index.php/Packages)
* -> svn+ssh://rostlab.org/mnt/project/subversion/snap2
* check for sufficient user rights on repository host `$username` and `$password` (contact juanmi@jmcejuela.com)
* user rights only valid for student cluster, note the change of host server to i12k-biolab01.informatik.tu-muenchen.de
* create local folder, supposed to contain future local git repository `$localgit`
* create local folder, supposed to contain current svn repository `$localsvn`
* download svn repository to local folder with `svn co svn+ssh://$username@i12k-biolab01.informatik.tu-muenchen.de/mnt/project/subversion/snap2 $localsvn`
* move to svn `cd $localsvn`
* extract all users, who previously worked on that repository with `svn log --xml | grep author | sort -u | perl -pe 's/.*>(.*?)<.*/$1 = /'`
* write all users into a file `$userstxt` with the format `user1 = First Last Name <email@address.com>`
* clone from student cluster with correct project directory and correct user credentials like `git svn clone --prefix=origin/ --stdlayout --authors-file=$userstxt svn+ssh://$username@i12k-biolab01.informatik.tu-muenchen.de/mnt/project/subversion/snap2 $localgit`
* possible error on Mac OS X 10.10. 'Can't locate SVN/Core.pm ...' can be solved by using `/usr/bin/git`
* insert password and watch it cloning (for troubleshooting refer to https://github.com/Rostlab/PP2_CS_WS_2015-16/wiki/HOWTO-access-rostlab-svn-repos)
* move tags and references and clean them with
  * `cp -Rf .git/refs/remotes/origin/tags/* .git/refs/tags/`
  * `rm -Rf .git/refs/remotes/origin/tags`
  * `cp -Rf .git/refs/remotes/* .git/refs/heads/`
  * `rm -Rf .git/refs/remotes`
* add local git repository to remote repository with `git remote add origin git@github.com:Rostlab/SNAP2.git`
* push to remote by `git push origin --all`