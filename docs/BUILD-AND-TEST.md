# Build, CI, and Validation

## Supported environment

- .NET SDK 8.0
- Linux, macOS, or Windows with the .NET 8 SDK

## Build from the repository root

Restore and build the validation project. Its project reference also builds the application:

```sh
dotnet restore tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj
dotnet build tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj --configuration Release --no-restore
```

Run the repository's executable validation harness:

```sh
dotnet run --project tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj --configuration Release --no-build
```

The test project is a standalone executable harness, not an xUnit/NUnit/MSTest project. Therefore `dotnet test` does not execute its custom checks. CI invokes the executable directly and returns a non-zero exit code when a check fails.

## Parser stream behavior

The metadata reader supports readable seekable and non-seekable streams. When the stream cannot seek, file size is reported as `-1`; the parser still reports the fixed header length and validates structural fields that do not require file-size bounds.

## CI status

GitHub Actions run `46260911033` completed successfully on the fix branch. The restore, build, and executable validation steps all passed. The added regression case covers a non-seekable stream.

The CI workflow runs on pushes and pull requests targeting `main`. The obsolete Windows desktop packaging workflow was removed because this repository is a .NET console/static-analysis tool, not a WPF or Windows Forms application.
