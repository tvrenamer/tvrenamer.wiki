1. Use a Mac OSX or Linux machine.
  - If you use a Windows machine, the file run-linux.sh, which needs to be included in the Linux distribution, may be written with Windows-style newlines (Issue #225)
  - It's possible this could be corrected by using Windows but telling Git to stick with Unix-style newlines, or by editing `build.xml` to correct the newlines as part of the packaging process.
  - But it's just easier to not use a Windows machine in the first place.
1. Update `src/main/tvrenamer.version` with the new version. Beta releases are in the format `0.8b1`. Commit the change and push it to the github repository.
1. Copy `etc/launch4j.properties` to the top level directory (alongside `build.xml`). Notice that this contains the `launch4j.path` setting
1. Download Launch4j for your operating system from http://launch4j.sourceforge.net. Extract the archive to the location specified in the `launch4j.properties` file.  (If you keep the default, that's just a folder above the `tvrenamer` source code.)
1. Run `ant dist.all`
1. Follow the instructions to sign and notarise the macOS releases: https://stackoverflow.com/a/53121755/1775648
1. [Create a new release](https://github.com/tvrenamer/tvrenamer/releases) with release notes that include all new features and bug fixes. Upload the 6 distributions from `dist/` to the new release
1. Perform beta testing on the release
1. Once you want to "push" out this release, update the `version.html` file in the (separate) tvrenamer/tvrenamer.github.com repository. This is then available publicly at https://github.com/tvrenamer/tvrenamer.github.com/blob/master/version.html and will show the "update available" dialog on everyone's client next time they launch.
1. Tell the world and party! 🎉 🍰 🚢 