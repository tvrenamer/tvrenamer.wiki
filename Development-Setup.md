## Libraries

TVRenamer depends on several libraries.  To run in development, TVRenamer expects to find the libraries in the `lib` top-level directory of the repository.

It's very easy to get that to happen.  TVRenamer uses [Ivy](http://ant.apache.org/ivy/) to manage dependencies.  See the following section about setting that up.

Since ivy is not a tremendously popular tool, there was some concern about depending on it.  For some time, the library files were actually checked in as source code.  If you really don't want to use ivy, you can check out the `former` branch from GitHub, and the libraries will be found in [`jars/main`](https://github.com/tvrenamer/tvrenamer/tree/former/jars/main) and [`jars/test`](https://github.com/tvrenamer/tvrenamer/tree/former/jars/test).  You could copy them into your `lib` directory, then go back to `master`, and everything should work ok.

But it's better to just use ivy.

Note that TVRenamer uses Eclipse [SWT](https://www.eclipse.org/swt/), which is not pure Java.  It relies on JNI libraries.  If you build and run as described below, it will all just work.  If you try to set something up to run differently, be sure you have the right SWT for your platform.

## Development Tools

### Ant

[Ant](http://ant.apache.org/) is the primary build tool and is basically required.  (You can get things to run using just an IDE, and there's also a Gradle option, but at the very least you should verify that the project builds and all the tests pass, using the Ant build file, before committing.)

The most important targets in the Ant build file are `clean`, `compile`, and `test`.

### Ivy

[Ivy](http://ant.apache.org/ivy/) is a dependency manager which uses the [Maven Central Repository](https://search.maven.org/), but integrates very easily with Ant.

Once you have Ant set up, all you need to do to install Ivy is copy the Ivy jar file into `<ant home>/lib/`.

To run ivy, just do `ant resolve`.

### Gradle

There is also a `build.gradle` file.  It has been tested and it worked.  You can build, run tests, and run the program.  However, `ant` remains the primary development tool (and the only one for some of the other tasks, like building distributions).  It can be possible that we change things and neglect to update the Gradle build file.

Feel free to use Gradle, and if you find it broken, to either fix it and submit a PR, or submit an Issue.  But if it's not working and you want to get things going, using `ant` is the way to go.

### Run Scripts

Run scripts are provided in the source code repository.

Again, to run, you need the libraries, which should be in the `lib` directory, and can be obtained via `ivy` by running `ant resolve`.  And, of course, that requires java and [ant](http://ant.apache.org/) being in your PATH.

Once the above is set up, you should then be able to get a clone of the repo running on OSX by cd'ing into the repository and running:
- `./etc/run-scripts/run-osx.sh -build`

A similar script is provided for Windows, for MinGW shells, which includes [git bash](https://gitforwindows.org/)
- `./etc/run-scripts/run-mingw.sh -build`

And, there is one for Ubuntu, called, you guessed it, `run-ubuntu.sh`.

_These scripts assume a 64-bit architecture.  If you are on a 32-bit machine, you would need to edit the swt library that is used._

In that same directory is a script called `run-linux.sh`, but that is intended for use with an uberjar.  It's part of the distribution.  It's not used during development.

The scripts can be trivially modified to other flavors (Cygwin, other Linuxes, ...); we just haven't had occasion to do so.

### Other Platforms

In the unlikely event that you really wanted to run on some other platform (Solaris, NetBSD, ...) you'd need to get a version of [SWT](https://www.eclipse.org/swt/) for that platform.  SWT is not pure Java, it relies on JNI libraries, so you need the right version for your platform.

### Command-Line Tools

The Ant build file also allows you to generate `javadoc`, run `checkstyle`, and run `findbugs`.

For the latter two, additional libraries are required.  They are automatically downloaded via `ant resolve`.  Unlike the main libraries, the tool libraries were *never* checked in to source code, so you really need to use `ivy` if you want them.

### IntelliJ

Some IntelliJ files are checked in to the repository, but intentionally in the "wrong" place in case you want to do your own thing.  They should not get in anyone's way.

If you want to use the files we've created, run the Python script `<repos>/etc/idea/prepare`.  This will move the files into place in `.idea` at the top level of the repository.

### Eclipse


The below preference changes need to be made to the default Eclipse setup to never allow tabs in any source code:
- Preferences -> Java -> Code Style -> Formatter.  Import and apply the 'TVRenamer Style Profile' from the file `etc/tv-renamer-formatter-profile.xml`.

The .project and .classpath files are excluded from source control.  When adding the source to eclipse you need to make the following changes to the Java Build Path:
- Add the swt jar for the platform you are developing on
- Add the junit4 'Library'
- Ensure that source folders are `src/main` and `src/test`

## Running

As described above, to run from source, you can use the scripts in `etc/run-scripts`.  You can also use `gradle run`.

If you want to use your own script or environment, note that on Mac OSX, you need to add `-XstartOnFirstThread` as a VM argument when starting the application. See [SWT Thread Access](http://stackoverflow.com/questions/7904388/swt-invalid-thread-access-on-mac-osx-eclipse-helios)

And, be sure you're using the right SWT library for your platform.

## Tricks and Tips

### preloadFolder

There is an undocumented feature that allows TVRenamer to automatically load all files beneath a given directory, causing it to automatically look up the information for the files it finds.  This is much faster than manually adding the folder using the button or drag-and-drop.

To enable this, edit the preferences file by hand.  The preferences file is stored as `~/.tvrenamer/prefs.xml`.  (Run TVRenamer and edit the preferences via the UI, at least once, to make sure that the `prefs.xml` file is created.)

Just add a line like this to prefs.xml:

```  <preloadFolder>/Users/me/Movies/TV/ripped</preloadFolder>```

If the folder doesn't exist, no warning is given.  To disable the feature, edit the `prefs.xml` file to either remove the line, or point it at a nonexistent/empty folder.

### Test Time

The jUnit tests in `TheTVDBProviderTest.java` actually go out to TheTVDB.com and download and parse information, and in fact do it on quite a number of examples.  There are a couple of smaller tests, and then `testGetEpisodeTitle` tests dozens of examples.  So, it's quite slow -- about 60 seconds for `testGetEpisodeTitle` alone.

If you're running tests often, and especially if you're not working on communication with the provider, you can comment out this test (by commenting out the `@Test` annotation), or all tests in the file, or even just some of the `@BeforeClass` annotations to reduce the number of examples that are executed by `testGetEpisodeTitle`.

Obviously, reinstate the code before doing final testing, though.

### Logging

Logging is written to stdout, and if anything goes wrong, there should be some pretty detailed logging.  Remember to check the console for any messages.

## Development Process

Any change should be developed in a feature branch (off `master`). Once complete, it can then be reviewed and merged into `master`.

Commit permissions lies with a small group of friends, but if you would like to contribute changes you are more than welcome.  It is easiest if you fork the `master` branch and make your changes so we can merge it into our main codebase.  For [information on forking and pull requests on Github](http://help.github.com/forking/).

### Code

A uniform style over the codebase is enforced.  A few of the decisions were admittedly arbitrary, but still enforced on the premise that consistency is a benefit in and of itself.  A [checkstyle](http://checkstyle.sourceforge.net/) configuration is kept in [`etc/checks.xml`](https://github.com/tvrenamer/tvrenamer/blob/master/etc/checks.xml).  All code must comply with those standards to be accepted into the code base.

Many constant values are declared in [Constants.java](https://github.com/tvrenamer/tvrenamer/blob/master/src/main/java/org/tvrenamer/model/util/Constants.java), which is imported by most files.  It is preferred that any new constant values be added there.  Keeping them all in one place makes it easier to review what we present to the user, and what "magic" values we're relying upon.

### Testing

Create JUnit tests for whatever 'backend' functionality you can. Please ensure that the test suite passes before committing to master or put your branch up for review and merging.

### Release

When we want to release we will branch master at that point and leave the branch so we can do any current version fixups.