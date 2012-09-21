# How to become a member of the development team

If you want to become a member of the development team, pull a read-only copy of the repository, and get coding.

Send us some patches, and if we like your stuff, we'll let you know.

Don't forget, we hate freedom.

# Project Source

## Source Management

tv-renamer primarily uses [GIT](http://git-scm.com/) as its source management software.

It can be accessed via:
- git://github.com/tvrenamer/tvrenamer.git
- https://github.com/tvrenamer/tvrenamer.git

### Branches

The two main branches are:
- *master*: The current stable release
- *devel*: The next scheduled release

*gh-pages* is used by github and not part of the project.

The remaining branches are topic branches that will eventually be merged into the *devel* branch.

## Source layout

- Directories
- *etc*: Application configuration files
- *lib*: Java libraries required by the application
- *res*: Graphical resources
- *src/main*: Application code
- *src/test*: JUnit tests for application