<mainpage-leftcolumn-start gutter="50px"/>


'''[[tovid suite|tovid]]''' is a collection of [http://www.gnu.org/copyleft/gpl.html GPL] DVD authoring tools for Linux; it can help you create your own DVDs for playback on your home DVD player. This is the '''[[Edit the wiki|tovid wiki]]''', the official homepage of tovid.

[https://github.com/tovid-suite/tovid/releases/download/v0.35.0/tovid-0.35.0.tar.gz Download] the latest version and read the '''[[tovid changelog | release notes]]'''

* [[#News|News]]
* [[#Intro|Intro]]
* [[#Get|Get]]
* [[#Help|Help]]
* [[#Learn|Learn]]
* [[#Contribute|Contribute]]
* [[#Develop|Develop]]


== News: ==

*'''Jan.28 2015 Tovid 0.35 is released!''' See [[#Get|this section]] for details.
*As of this release, mencoder has been removed and transcode is no longer a 'hard' dependancy, simplifying things for people who had difficulty installing those programs. As well makexml and makemenu have been removed as their functions are duplicated in the 'tovid disc' command. (see manpage for details, also [[Making a DVD with text menus]]).
*Now avconv (libav.org) is supported as well as ffmpeg.

* ''' July 23, 2011 tovid 0.34 released !'''  See [[#Get|this section]] for details.

*tovid needs a new owner! Please see [[New owner|this page]] if you are interested.
:Note: this does not mean the project is dead, just that development is curtailed.  Bugfixes will still be released, especially to keep up with fast moving backends like ffmpeg.  A new python developer would be most welcome !
== ==
== Intro ==
* See [[screenshots]] of what tovid can do
* Read a [[simple example]] of how to use tovid
* Peruse some [[media coverage]] of tovid
* See what's coming in the [[tovid changelog/upcoming | next release]]
* [[Report a bug]] you've discovered

== Get ==

# Get the [[tovid dependencies]]
# Download {{LatestTarball}}
# Install like this:
 $ tar -xzf {{LatestRelease}}.tar.gz
 $ cd {{LatestRelease}}
 $ su -c "./setup.py install"
 or
 $ sudo ./setup.py install

See [[Installing tovid]] for longer instructions, and for distribution-specific packages.

== Help ==
'''Help yourself!'''

* Be sure to read the [[Tovid manual|tovid manual]]
<!--* Be sure to [http://readthedocs.org/projects/wapcaplet/tovid/docs/man/tovid.html read the manpages]-->
* If manpages bore you, try some of the [[:Category:HOWTO|HOWTOs]] and [[:Category:Reference|References]]
* Something wrong? Could be one of the [[known bugs]] or [[common tovid problems]]

'''Or, ask someone else for help:'''

* Visit the [http://groups.google.com/group/tovid-users user group / mailing list] to get help, report bugs, and discuss ideas.
:(Note that the '#tovid' IRC channel on freenode.net is no longer being used.)

== Learn ==
'''Follow our HOWTOs to make our [[Screenshots|screenshots]] your own:'''
* [[Making a DVD with text menus]]
* [[Making a DVD with thumbnail menus]]
* [[Making a DVD with slideshow(s)]] or mixed video and slides
* [[Making a DVD from YouTube Videos]]

'''Getting to know the tovid suite:'''
* [[Using the tovid command-line]]

'''Fundamentals of video:'''
* [[Aspect ratio and safe area]]
* [[Video disc formats]]
* [[Video authoring references]]

'''Other good things to know:'''
* [[Capturing a frame from a video]]
* [[Extracting audio from a movie]]
* [[Video encoding tips]]
* [[DVD Chapters|Make DVD chapter menus]]
* [[Progressive half-speed]]
* [[dvsd field order and mplayer|DV field order correction]]

== Contribute ==

* Tell us [[What's wrong with tovid|what's wrong]] with tovid
* Add to the [[tovid todo list]]
* [[Become a contributor]]
* [[Edit the wiki]]

== Develop ==

''Please note: The website you currently see at http://www.tovid.org/ is NOT official, and is not affiliated in any way with the tovid development team.''

* [[tovid changelog]]
* [[Development plans]]
* [[Installing_tovid#Git | Install tovid from Git]]
* [https://github.com/tovid-suite/tovid tovid on Github]

<mainpage-endcolumn />

<mainpage-rightcolumn-start/>

<div style="margin-top:1em;">


====Tovid demo====

[[File:Tovid demo|288px]]
[http://youtube.com/watch?v=OjMzY1wI0J8 larger size]
====Switched-menus demo====

[[File:Tovid todisc switched menu demo|288px]]
[http://youtube.com/watch?v=c1WwXg4FNjU larger size] 
====New: Slideshow and video====

[[File:Todisc sldieshow and video menu|288px]]
[http://www.youtube.com/watch?v=dpl9TFJzD9E larger size] · [[Making_a_DVD_with_slideshow(s)|learn about it]] 
====Todisc: showcase nothing====

[[File:Showcase nothing|288px]]
[http://www.youtube.com/watch?v=y1OZhtecRpM larger size] ·   [[Making_a_DVD_with_thumbnail_menus#Nothing|learn about it]] </div>

<mainpage-endcolumn />

__NOTOC__
__NOEDITSECTION__
