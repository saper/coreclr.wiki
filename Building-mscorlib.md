We try to build mscorlib on Unix (FreeBSD) using Mono: xbuild + mcs

Using `windres` from GNU Binutils for native resource generation and [mingwrt and win32api](http://sourceforge.net/projects/mingw/files/MinGW/Base/) as "Windows SDK"

Preliminary attempt: https://github.com/saper/coreclr/tree/work04

Issues:
- [x] Use CLR host command to run .NET utilities (`mono ...` or `corerun ....`)

- [x] Lowercase names for utilities

- [x] [Mono bug 31444](https://bugzilla.xamarin.com/show_bug.cgi?id=31444): `xbuild` does not accept `Condition="!Exists($(NuGetToolPath))"` need to change to `Condition="!Exists('$(NuGetToolPath)')"` - according to https://github.com/dotnet/corefx/pull/286 xbuild's behaviour is correct - filed [bug](https://bugzilla.xamarin.com/show_bug.cgi?id=31444) for discussion.

- [x] Use `windres` for non-Windows platforms

- [ ] No `DownloadFile` for nuget.exe

- [ ] [Mono bug 24211](https://bugzilla.xamarin.com/show_bug.cgi?id=24211) Property references in item metadata are not resolved - causes `/tmp/tmp63e516d3.tmp: DefineConstants: not found` problem

- [ ] `error : Error building target GenerateSplitStringResources: Object reference not set to an instance of an object`

- [ ] [Mono bug 31445](https://bugzilla.xamarin.com/show_bug.cgi?id=31445) crash in `$([MSBuild]::MakeRelative($(BclSourcesRoot), %(Identity))`

- [ ] unimplemented `$(registry:...`

- [ ] replace `BclRewriter`

- [ ] check metadata of the generated `mscorlib.dll`. Roslyn adds `/runtimemetadataversion:v4.0.30319`, VS adds `/test:moduleName=CommonLanguageRuntimeLibrary`.