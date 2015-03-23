![tovid.png](http://coach.dynu.com/images/tovid.png)

###Welcome to the tovid wiki!

This page provides download links and instructions for installing tovid.

#### Use the source 

For platform-independent installation, you can use the source '''.tar.gz'''. First install all tovid dependencies, to prevent potential problems.

Next, download tovid-0.35.0.tar.gz. This tarball contains everything you need to run tovid and the GUI. Save this somewhere on your computer (for now, we'll assume it's saved in '''~/Downloads/''').

To extract the tarball, open a terminal window (such as XTerm, RXVT, or Konsole) and type the following commands, substituting for '''~/Downloads''' the path where you saved the .tar.gz:

 `$ cd ~/Downloads`
 `$ tar -xzvf tovid-0.35.0.tar.gz`
 `$ cd tovid-0.35.0`
 `$ ./setup.py build`

Then:

 $ sudo ./setup.py install
 or
 `$ su -c './setup.py install'`

depending on your distribution (Ubuntuers should use `sudo`). You will be prompted for the root password to install tovid system-wide. If you decide you don't want tovid installed anymore, run:

` $ sudo ./setup.py uninstall`
 or
 `$ su -c './setup.py uninstall'`

from the original installation directory ('''~/Downloads/tovid-0.35.0''') as root.

#### Git

If you want to get the latest code directly from the development repository, you will need to install [Git](http://git-scm.com) and [txt2tags](http://txt2tags.sourceforge.net) first. Assuming you want to put the tovid installer in '''~/Downloads''':

` $ cd ~/Downloads`
 `$ <nowiki>git clone https://github.com/tovid-suite/tovid.git</nowiki>`
 `$ cd tovid`
 `$ ./setup.py build`
 `$ ./setup.py build_docs`
 `$ ./setup.py build_tovid_init`

then, as before:

 `$ sudo ./setup.py install`
 or
 `$ su -c './setup.py install'`

You should now have the latest version installed (bugs and all!) You can keep in sync with updates by doing:

 `$ cd ~/Downloads/tovid`
 `$ git pull`

followed by a re-install (<code>sudo ./setup.py install</code>). See the [Official Git Tutorial](http://git-scm.com/docs/gittutorial) for more about dealing with git.

#### Platform-specific instructions

Until the distribution-specific packages catch up to the latest release, it is recommended that you use Git or use the source instead of an outdated package from your distribution.

If you have created a tovid package, please add links/instructions above.

