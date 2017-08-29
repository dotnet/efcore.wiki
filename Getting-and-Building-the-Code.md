## Prerequisites
The following prerequisites are required to work with the EF Core code:

* [**Visual Studio 2017 15.3**](https://www.visualstudio.com/downloads/)
* [**.NET Core 2.0 SDK**](https://github.com/dotnet/core/blob/master/release-notes/download-archives/2.0.0-download.md)

## Clone the repository
Using your favorite [git](http://git-scm.com/) client, clone the repository.

``` Batchfile
git clone https://github.com/aspnet/EntityFrameworkCore.git
```

## Build initialization

Run at least the following before using Visual Studio for the first time:

``` Batchfile
build /t:Compile
```

If you get a warning about putting the new SDK in your Path, then make sure to do that before opening Visual Studio.

## Build from the command line
To build and run tests:
``` Batchfile
build
```
To build and create packages without running tests:
``` Batchfile
build /t:Package
```

## Build from Visual Studio
* Just open the .sln file. (After running the build initialization from the command line and updating your Path if needed.)
* NuGet packages will already have been restored, so you can switch off auto package restore in Visual Studio.

**Solving common build errors**

1. Check that the package source URLs listed in the Nuget.config file in the root of the repository are accessible.
2. Clean the source directory. `git clean -xid` will clean files in the EF source directory. 
3. Clear nuget packages and caches. `nuget.exe locals all -clear` will delete the NuGet caches. (You can get nuget.exe from <https://dist.nuget.org/index.html> or use `dotnet nuget`).
4. Reinstall .NET Core CLI. Our build script automatically installs a version to `%LOCALAPPDATA%\Microsoft\dotnet`.

### Run tests

Our tests are written using [xUnit.net 2.0](https://github.com/xunit/xunit), and can be run [TestDriven.Net](http://www.testdriven.net/). You may need to [tweak the TestDriven.NET installation](https://github.com/jcansdale/TestDriven.Net-Issues/issues/76#issuecomment-288583932) to get it working with the latest VS.

Other test runners may also work--people have had luck with the ReSharper test runner and the CodeRush runner.

### ReSharper

Some people on the team use [ReSharper](https://www.jetbrains.com/resharper/download/) to increase productivity. Currently the EAP builds of the latest release seem to be working well. Some people see better performance if ReSharper testing support is disabled.
