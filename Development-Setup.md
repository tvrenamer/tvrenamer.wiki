## Development Tools

### Ant

[Ant](http://ant.apache.org/) is the primary build tool and is basically required.  (You can get things to run using just an IDE, but at the very least you should verify that the project builds and all the tests pass, using the Ant build file, before committing.)

The most important targets in the Ant build file are `clean`, `compile`, and `test`.

### Run Scripts

Run scripts are provided in the source code repository.  Assuming [ant](http://ant.apache.org/) and java are in your PATH, you should be able to get a clone of the repo running on OSX by cd'ing into the repository and running:
- `./etc/run-scripts/run-osx.sh -build`

A similar script is provided for Windows, for MinGW shells, which includes [git bash](https://gitforwindows.org/)
- `./etc/run-scripts/run-mingw.sh -build`

The scripts can be trivially modified to work for Linux or Cygwin; we just haven't had occasion to do so.

### Command-Line Tools

The Ant build file also allows you to generate `javadoc`, run `checkstyle`, and run `findbugs`.

For the latter two, additional libraries are required.  See next section.

### Libraries

All the libraries required to run the app are checked in as source code, in `jars/main`.  The ones required for unit tests are checked in to `jars/test`.

However, some other libraries, such as those required to run `checkstyle` and `findbugs`, are not checked in.  To acquire them, use [Ivy](http://ant.apache.org/ivy/).

Once you have Ant set up, it's very easy to install Ivy. You simply copy the Ivy jar file into `<ant home>/lib/`.

To run ivy, just do `ant resolve`.

### IntelliJ

Some IntelliJ files are checked in to the repository, but intentionally in the "wrong" place in case you want to do your own thing.  They should not get in anyone's way.

If you want to use the files we've created, run the Python script `<repos>/etc/idea/prepare`.

### Eclipse

The below preference changes need to be made to the default Eclipse setup to never allow tabs in any source code:
- Preferences -> Java -> Code Style -> Formatter.  Import and apply the 'TVRenamer Style Profile' from the file `etc/tv-renamer-formatter-profile.xml`.

The .project and .classpath files are excluded from source control.  When adding the source to eclipse you need to make the following changes to the Java Build Path:
- Add the swt jar for the platform you are developing on
- Add the junit4 'Library'
- Ensure that source folders are `src/main` and `src/test`

## Running

As described above, to run from source, you can use the scripts in `etc/run-scripts`.

If you want to use your own script or environment, note that on Mac OSX, you need to add `-XstartOnFirstThread` as a VM argument when starting the application. See [SWT Thread Access](http://stackoverflow.com/questions/7904388/swt-invalid-thread-access-on-mac-osx-eclipse-helios)

## Development Process

Any change should be developed in a feature branch (off `master`). Once complete, it can then be reviewed and merged into `master`.

Commit permissions lies with a small group of friends, but if you would like to contribute changes you are more than welcome.  It is easiest if you fork the `master` branch and make your changes so we can merge it into our main codebase.  For [information on forking and pull requests on Github](http://help.github.com/forking/).

### Code

A uniform style over the codebase is enforced.  A few of the decisions were admittedly arbitrary, but still enforced on the premise that consistency is a benefit in and of itself.  A checkstyle configuration is kept in `etc/checks.xml`.  All code must comply with those standards to be accepted into the code base.

### Testing

Create JUnit tests for whatever 'backend' functionality you can. Please ensure that the test suite passes before committing to master or put your branch up for review and merging.

### Release

When we want to release we will branch master at that point and leave the branch so we can do any current version fixups.

