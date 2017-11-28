1. Update `src/main/tvrenamer.version` with the new version. Beta releases are in the format `0.8b1`. Commit the change and push it to the github repository.
1. Copy `etc/build.properties.template` to `build.properties`. Notice that this contains the `launch4j.path` setting
1. Download Launch4j for your operating system from http://launch4j.sourceforge.net. Extract the archive to the location specified in the `build.properties` file.  (If you keep the default, that's just a folder above the `tvrenamer` source code.)
1. Run `ant dist.all`
1. [Create a new release](https://github.com/tvrenamer/tvrenamer/releases) with release notes that include all new features and bug fixes. Upload the 6 distributions from `dist/` to the new release
1. Perform beta testing on the release
1. Once you want to "push" out this release, update the `version.html` file in the (separate) tvrenamer/tvrenamer.github.com repository. This is then available publicly at https://github.com/tvrenamer/tvrenamer.github.com/blob/master/version.html and will show the "update available" dialog on everyone's client next time they launch.
1. Tell the world and party! 🎉 🍰 🚢 