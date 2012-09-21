# The Changelog of TV-Renamer releases

# Changelog

### v0.5

*Released on Sept 29, 2011*
[release](http://code.google.com/p/tv-renamer/downloads/list?can=1&q=%220.5+for%22&colspec=Filename+Summary+Uploaded+Size+DownloadCount) [source](http://github.com/tvrenamer/tvrenamer/tree/0.5)
- Correctly detecting show information (title, season and episode) from filenames only (i.e not in the show’s folder)
- Naming multiple show files at once
- Moving files to a selected destination folder
- Change from DOM-based to SAX parsing
- Get a list of filename inputs we will support
- Vipul has a list from downloading stuff
- Add Dave Keane’s regex
- Add regex from Issue #25
- Add runtime caching of XML data
- Stop overwrites of existing files
- Proxy support
- Preferences, backed by files
- Decide how best to handle [pull requests](http://github.com/tvrenamer/tvrenamer/forkqueue) (such as [where the code has diverged](http://github.com/craftyfirefox/tvrenamer/network))
- Close fixed issues

### v0.4.1

*Released on Nov 10, 2009*
[release](http://code.google.com/p/tv-renamer/downloads/list?can=1&q=0.4.1&colspec=Filename+Summary+Uploaded+Size+DownloadCount) [source](http://github.com/tvrenamer/tvrenamer/tree/0.4.1)
- Major overhaul of build script and procedure.
- Updated OSX SWT version to 3.6M3 so Drag and Drop now works
- Fix release files

### v0.4

*Released on Nov 10, 2009*
[release](http://code.google.com/p/tv-renamer/downloads/list?can=1&q=%220.4+for%22&colspec=Filename+Summary+Uploaded+Size+DownloadCount) [source](http://github.com/tvrenamer/tvrenamer/tree/0.4)
- Support for 64-bit JVM's
- Updated to use TVRage's new xml feed format, the program should work now
- Drag and drop of files is now supported
- You can now manually override the show's title. In addition, pressing enter while inside the show title or format fields will apply the changes
- Removed success dialog, now prints success message in the status bar (bottom of window)

### v0.3

*Released on 22 April 2009*
[release](http://code.google.com/p/tv-renamer/downloads/list?can=1&q=0.3&colspec=Filename+Summary+Uploaded+Size+DownloadCount)
[source](http://github.com/tvrenamer/tvrenamer/tree/e02900719556b68613b9ca9831ac2e7b514b3545)
- Updated to use TVRage's new xml feed format, the program should work now.
- Drag and drop of files is now supported.
- You can now manually override the show's title. In addition, pressing enter while inside the show title or format fields will apply the changes.
- Fixed crashing on Mac OS X.
- Removed success dialog, now prints success message in the status bar (bottom of window).

### v0.2

*Released on 26 April 2008*
[release](http://code.google.com/p/tv-renamer/downloads/list?can=1&q=0.2&colspec=Filename+Summary+Uploaded+Size+DownloadCount) [source](http://github.com/tvrenamer/tvrenamer/tree/0.2)
- Show and Episode information is now provided by TVRage's xml feeds, http://www.tvrage.com/xmlfeeds.php.
- Users can now provide a format string to rename the files by.
- Users are now provided with list of options for the show, in case the selected show is incorrect.
- Now correctly handles nested folders, e.g.
<pre>
    D:\tv\Battlestar Galactica\**Season Four**\battlestar.galactica.402.mkv
    D:\tv\Battlestar Galactica\battlestar.galactica.402.mkv</pre>

### v0.1

*Released on 05 April 2008*
[source](http://github.com/tvrenamer/tvrenamer/tree/0.1)
- Initial release.
- Renames files based on data provided by TVRage, http://www.tvrage.com.