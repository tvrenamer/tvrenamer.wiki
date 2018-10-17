* You need [Ant](http://ant.apache.org/) and [Ivy](http://ant.apache.org/ivy/) installed
* You need to be on a 64-bit machine
* run `ant resolve`
* Use a run script to build and run the application:
  - On Mac OS X `./etc/run-scripts/run-osx.sh -build`
  - On Windows, using [Git Bash](https://gitforwindows.org/): `./etc/run-scripts/run-mingw.sh -build`
    - could easily be edited for Cygwin or other similar environment
  - on Linux: `run-ubuntu.sh`
    - presumably runs on any Linux flavor, just hasn't been tested outside of Ubuntu

See [Development Process](https://github.com/tvrenamer/tvrenamer/wiki/Development-Setup) for more details