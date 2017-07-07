## Warning: Stabilization is happening...

Because everything is in pre-release state, things are hard to get working reliably. If you end up with a VS that kind of works and kind of runs tests, then that's about the best that can be hoped for right now.

## Prerequisites
In order to work with the code base, you'll first need to install the following (order seems to matter):

* [**Visual Studio 2017 15.3 Preview 3**](https://www.visualstudio.com/vs/preview/)
* [**.NET Core 2.0 Preview 2 SDK**](https://github.com/dotnet/core/blob/master/release-notes/download-archives/2.0.0-preview2-download.md)

## Clone the repository
Using your favorite [git](http://git-scm.com/) client, clone the repository.

``` Batchfile
git clone https://github.com/aspnet/EntityFramework.git
```

## Build from Visual Studio
* *Do not build on the command line first!* If you have built on the command line, then `git clean -xdf` or similar to clean the solution.
* Either use dotnet restore (do not use the build command) on the command line to restore NuGet packages, or make sure that NuGet Package Restore is turned on in Visual Studio. You'll likely get better perf if you turn off automatic package restore while working.

**Solving common build errors**

1. Check that the package source URLs listed in the Nuget.config file in the root of the repository are accessible.
2. Clean the source directory. `git clean -xid` will clean files in the EF source directory. 
3. Clear nuget packages and caches. `nuget.exe locals all -clear` will delete the NuGet caches. (You can get nuget.exe from <https://dist.nuget.org/index.html> or use `dotnet nuget`).
4. Reinstall .NET Core CLI. Our build script automatically installs a version to `%LOCALAPPDATA%\Microsoft\dotnet`.

### Run tests

Our tests are written using [xUnit.net 2.0](https://github.com/xunit/xunit), and can be run [TestDriven.Net](http://www.testdriven.net/), although it is hard to get this working with the latest VS pre-release version. The ReSharper test runner works better for some people. Given the rapid iteration of the pre-release platform we are building on top of, we do not ensure that other test runners work. Once things stabilize, we will support other test runners. 

## Build from Command Prompt
You can also build and run tests from Command Prompt using the following.
``` Batchfile
build
```