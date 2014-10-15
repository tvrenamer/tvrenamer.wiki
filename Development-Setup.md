## Source Control

TV-Renamer uses [Git](http://git-scm.com/) for source control. The [Pro Git book](http://progit.org/book/) is really good reference.

### Process

The process is that a large bug/feature should be developed in a feature branch (off `master`). Once complete, it can then be reviewed and merged into `master`. Bugs and very small features (i.e. a single commit) can be committed directly to `master`.

Commit permissions lies with a small group of friends, but if you would like to contribute changes you are more than welcome.  It is easiest if you fork the `master` branch and make your changes so we can merge it into our main codebase.  For [information on forking and pull requests on Github](http://help.github.com/forking/).

### Testing

Create JUnit tests for whatever 'backend' functionality you can. Please ensure that the test suite passes before committing to master or put your branch up for review and merging.

### Release

When we want to release we will branch master at that point and leave the branch so we can do any current version fixups.

## Development Tools

### Eclipse

Eclipse is the IDE of choice for most Java developers. The below preference changes need to be made to the default Eclipse setup to never allow tabs in any source code:
- Preferences -> Java -> Code Style -> Formatter.  Import and apply the 'TVRenamer Style Profile' from the file `etc/tv-renamer-formatter-profile.xml`.

The .project and .classpath files are excluded from source control.  When adding the source to eclipse you need to make the following changes to the Java Build Path:
- Add the swt jar for the platform you are developing on
- Add the junit4 'Library'
- Ensure that source folders are `src/main` and `src/test`

On Mac OSX, you need to add `-XstartOnFirstThread` as a VM argument when running that application. See http://stackoverflow.com/questions/7904388/swt-invalid-thread-access-on-mac-osx-eclipse-helios