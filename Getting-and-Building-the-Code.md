# Master branch
Following instructions are for current **master** branch only. For building release/2.x branches go to [Earlier versions](https://github.com/aspnet/EntityFrameworkCore/wiki/Getting-and-Building-the-Code/_edit#earlier-versions).

## Prerequisites
The following prerequisites are required to work with the EF Core code:

* [**Visual Studio 2019 16.0 Preview 3.0**](https://visualstudio.microsoft.com/vs/preview/)
* **.NET Core 3.0.100 Preview SDK** (Installed by build script automatically)

## Clone the repository
Using your favorite [git](http://git-scm.com/) client, clone the repository.

``` Batchfile
git clone https://github.com/aspnet/EntityFrameworkCore.git
```

## Build
To build the code just call build[.cmd/.sh]. This will install preview SDK as needed, restore packages, and build all projects. This does not run tests.
``` Batchfile
build
```

`build` script has different arguments to perform specific actions. The full list of arguments can be found via `build -h` command. Arguments for common actions are listed in table below. The repository root directory also contains cmd/sh files to invoke some of them directly.

| build argument | action | script file |
| --- | --- | --- |
| -restore | Restore packages. | restore.cmd |
| -build | Build all projects. | build.cmd |
| -test | Build and run all tests. | test.cmd |
| -pack | Build and produce NuGet packages. | None |

## Using Visual Studio
Since the build script uses preview SDK, in order to make sure Visual studio (or any other IDE) is using same SDK, certain environment variables need to be set. In order to configure local environment and open solution file in Visual Studio, run following command:

```batchfile
startvs.cmd EFCore.sln
```

You can inspect the script and configure similar for other IDEs.

### Run tests

Our tests are written using [xUnit.net](http://xunit.github.io/), and can be run with VS Test Explorer or [TestDriven.Net](http://www.testdriven.net/). You may need to [tweak the TestDriven.NET installation](https://github.com/jcansdale/TestDriven.Net-Issues/issues/76#issuecomment-288583932) to get it working with the latest VS.

Other test runners may also work--people have had luck with the ReSharper test runner and the CodeRush runner.

***


# Earlier versions
## Prerequisites
The following prerequisites are required to work with the EF Core code:

* [**Visual Studio 2017 15.8**](https://www.visualstudio.com/downloads/)
* **.NET Core 2.2 Preview SDK** (Installed by build script automatically)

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

If you get a ⚠️ warning about KoreBuild using different dotnet than the one which exists in PATH variable, then you need to update your PATH variable such that dotnet installed by KoreBuild in `%USERPROFILE%` appears before any other dotnet installed. Only after that opening solution in Visual Studio will work correctly. See Updating PATH to use preview .NET Core SDK under Build from Visual Studio for more information on steps.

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

**Updating PATH to use preview .NET Core SDK**
* Since KoreBuild installs preview version of .NET Core SDK in `%USERPROFILE%` folder, your path needs to use that dotnet for VS to work correctly. Especially the preview version of dotnet should appear before any other dotnet in your PATH variable. You can either set your environment variables globally and just open solution in VS normally or you can set PATH variable locally in command line and open solution from command line.
Following are steps to update PATH locally & open solution in VS in PowerShell. Similar steps can be used in any other command terminal. (drop `/x64` if you are on 32 bit machine)
```PowerShell
.\build /t:Compile
$env:PATH="$env:USERPROFILE/.dotnet/x64;"+$env:PATH
.\EFCore.sln
```

**Solving common build errors**

1. Check that the package source URLs listed in the Nuget.config file in the root of the repository are accessible.
2. Clean the source directory. `git clean -xid` will clean files in the EF source directory. 
3. Clear nuget packages and caches. `nuget.exe locals all -clear` will delete the NuGet caches. (You can get nuget.exe from <https://dist.nuget.org/index.html> or use `dotnet nuget`).
4. Reinstall .NET Core CLI. Our build script automatically installs a version to `%USERPROFILE%\.dotnet`.

### Run tests

Our tests are written using [xUnit.net 2.0](http://xunit.github.io/), and can be run with [TestDriven.Net](http://www.testdriven.net/). You may need to [tweak the TestDriven.NET installation](https://github.com/jcansdale/TestDriven.Net-Issues/issues/76#issuecomment-288583932) to get it working with the latest VS.

Other test runners may also work--people have had luck with the ReSharper test runner and the CodeRush runner.

### ReSharper

Some people on the team use [ReSharper](https://www.jetbrains.com/resharper/download/) to increase productivity. Currently the EAP builds of the latest release seem to be working well. Some people see better performance if ReSharper testing support is disabled.
