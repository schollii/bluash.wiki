Welcome to bluash (pron. Blue Ash)! This is a very small Open Source project to develop a simple Lua-based shell scriping library that can be used instead of Windows Batch scripting. I.e., a Lua module that will provide various Lua "classes" and functions and globals that will make it really easy to do what is so excruciatingly painful and annoying in Batch scripting. 

Before deciding to develop bluash, I looked at varoius other options:

* PowerShell: 
  * very nice object-oriented shell, 
  * a huge advancement over Batch, 
  * but I find the syntax to be still too verbose and clunky with $_ and such, 
  * and it takes too long to start
* Javascript: 
  * nice balance between simplicity and power 
  * but because of its origin as a web browser based language, it is much more cumbersome to make available as a command line tool than it is to install Lua (on Mac and Linux); 
  * On Windows, WSH (Windows Scripting Host) made it straightforward to use, in principle, but I was never able to make it work, which indicates that WSH is again not as simple as "download and install", the case for Lua. Also WSH is no longer supported
* Python: 
  * nice simple syntax, powerful standard library, many platforms
  * in fact it is comparable in scope of capabilities to PowerShell (especially if combined with a module that interfaces to .NET)
  * but that slows down startup time, makes installation much bigger
* Bash: 
  * the most popular shell on Linux is available on Windows
  * but none of the standalone distributions are maintained, they are out of date and way behind the current bash development
  * and environments like cygwin or msys have much too large footprint, just want one easy-to-install to install package

Lua has a small footprint, is easy to install, exists on many platforms, and has an easy syntax (although not as nice as Python's).

Here are some things I have needed to do with Batch files: 

1. use command line arguments given to script
1. read and write environment variables
1. combine character strings and numbers into other strings 
1. branch on conditions
1. loop over lists of files, extension types, folders, etc
1. various filesystem operations like copy or move files, list files in a folder, walk filesystem, find all files that satisfy some condition on filename or content, etc
1. start and stop processes, capture and parse their output, send them input created in script, branch based on exit code of process
1. call "sub procedures"

# Usage Examples

The following pages list ideas of how Lua could provide lightweight support to make all of the above easy (Note: not everything mentioned above or below is covered in those pages yet):

* [basics](wiki/Usage-Examples:-Basics): use command line arguments given to script, call "sub procedures", branch on conditions
* [string ops](wiki/Usage-Examples:-Strings-Ops): combine character strings and numbers into other strings
* [iterations](wiki/Usage-Examples:-Iteration,-Looping): loop over lists of files, extension types, folders, etc
* [env vars](wiki/Usage-Examples:-Environment-Vars): read and write environment variables
* [filesystem](wiki/Usage-Examples:-File-System): various filesystem operations like copy or move files, list files in a folder, walk filesystem, find all files that satisfy some condition on filename or content, etc
* [OS commands](wiki/Usage-Examples:-OS-Commands): start and stop processes, branch based on exit code of process
* [Piping](wiki/Usage-Examples:-Piping): capture and parse their output, send them input created in script,