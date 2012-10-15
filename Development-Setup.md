# Source Control

tv-renamer uses [Git](http://git-scm.com/) for source control. The [Pro Git book](http://progit.org/book/) is really good reference guide with examples and theory.

The git repo is hosted at [Github](http://github.com/tvrenamer/tvrenamer).  Git will hold the day-to-day code, but on each release the history will be exported from git and imported into the Google Code Mercurial repo.

Development will mainly take place in the 'devel' branch.  When a release is ready, the code will be tagged and merged back into the default (master) branch.  

Commit permissions lies with a small group of friends, but if you would like to contribute changes you are more than welcome.  It is easiest if you fork the devel branch and make your changes so we can merge it into our main codebase.  For [information on forking and pull requests on Github](http://help.github.com/forking/).

# Development Tools

## Eclipse

Eclipse is the IDE of choice for most Java developers. The below preference changes need to be made to the default Eclipse setup to never allow tabs in any source code:
- Preferences -> General -> Java -> Formatter.  Import the 'TVRenamer Style Profile' from the file etc/tv-renamer-formatter-profile.xml.  Apply it to all projects to just the tvrenamer project.

The .project and .classpath files are excluded from source control.  When adding the source to eclipse you need to make the following changes to the Java Build Path:
- Add the swt jar for the platform you are developing on
- Add the junit4 'Library'
- Ensure that source folders are `src/main` and `src/test`

On Mac OSX, you need to add `-XstartOnFirstThread` as a VM argument when running that application. See http://stackoverflow.com/questions/7904388/swt-invalid-thread-access-on-mac-osx-eclipse-helios

# Feature Development

Most new features are driven off needs from the development team and bugs raised by users.