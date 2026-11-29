# IL2CPP-Dumper-.NET

A lightweight, modular **.NET 8** toolkit for inspecting Unity **IL2CPP metadata and binary formats**.

The project focuses on authorized static analysis: readable code, deterministic parsing, structured output, and a testable architecture.

> **Status:** Early development. Core metadata header parsing and binary format detection are implemented; deeper IL2CPP analysis remains in progress.

## Implemented capabilities

- IL2CPP metadata magic and version validation
- Current core metadata header section-table reading
- Structural validation of section offsets and sizes
- Coarse metadata-version capability profiles
- Binary signature detection for ELF32/64, PE, Mach-O, fat Mach-O, Nintendo Switch NSO, and WebAssembly
- Structured JSON output
- Modular parser, analysis, and export components
- Validation harness covering valid and malformed metadata, including non-seekable input streams

## Planned work

- Version-specific extended metadata header layouts
- Correct interpretation of section fields that represent element counts
- Metadata table parsing and higher-level type/method analysis
- Richer binary inspection and structured reports
- Authorized sample corpus and broader regression coverage
- Google Colab Run-n-Go workflow

## Project structure

```text
IL2CPP-Dumper-.NET/
├── src/IL2CPP.Dumper/
│   ├── Core/
│   │   ├── Analysis/
│   │   ├── Binary/
│   │   ├── Export/
│   │   └── Metadata/
│   └── Program.cs
├── tests/IL2CPP.Dumper.Tests/
│   └── Program.cs
├── docs/
│   └── BUILD-AND-TEST.md
├── .github/workflows/
├── LICENSE
└── README.md
```

## Requirements

- .NET SDK 8.0
- A supported environment for the .NET 8 runtime

There are currently no external runtime dependencies.

## Build

Run from the repository root:

```sh
dotnet restore tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj
dotnet build tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj --configuration Release --no-restore
```

The test project references the application project, so building it also builds the CLI.

## Run validation

The current checks are implemented as a standalone executable harness, not an xUnit/NUnit/MSTest project:

```sh
dotnet run --project tests/IL2CPP.Dumper.Tests/IL2CPP.Dumper.Tests.csproj --configuration Release
```

**Verified CI result:** 7/7 validation checks passed on the pull request branch. CI executes the harness directly. See [Build, CI, and Validation](docs/BUILD-AND-TEST.md).

## Usage

Show help:

```sh
dotnet run --project src/IL2CPP.Dumper -- --help
```

Inspect an IL2CPP metadata file:

```sh
dotnet run --project src/IL2CPP.Dumper -- --metadata ./global-metadata.dat
```

Detect a binary format:

```sh
dotnet run --project src/IL2CPP.Dumper -- ./GameAssembly.dll
```

At this stage, metadata mode parses the header and binary mode detects the file signature; neither claims complete IL2CPP reconstruction.

## Development workflow

- **Acode:** source editing environment.
- **GitHub:** source of truth, version control, and CI.
- **Google Colab:** optional build and test environment for portable development.

## Scope and safety

This project is intended for **authorized static analysis** of binaries and metadata. It does not provide DRM or license circumvention, protection bypass, unauthorized memory dumping, or unauthorized access to software, data, or systems. Only inspect files you are legally permitted to analyze.

## Compatibility note

IL2CPP metadata layouts vary across Unity generations. A numeric metadata version alone may not identify every sub-version; the 24.x family contains multiple variants. Current version profiles are a coarse capability layer, not a guarantee of compatibility with every Unity/IL2CPP build.

## Roadmap

- [x] Project skeleton and modular core
- [x] Binary format detection
- [x] Metadata header reader and structural validation
- [x] Metadata version capability profile
- [x] Initial validation harness
- [ ] Version-specific extended headers
- [ ] Metadata tables, types, methods, generics, and attributes
- [ ] Higher-level static analysis and exports
- [ ] Colab Run-n-Go workflow

## Contributing

Contributions should improve correctness, portability, documentation, testing, or maintainability. Document version-specific assumptions and add focused positive and negative tests for parser changes.

## License

MIT License. See [LICENSE](LICENSE). Third-party components retain their own licenses and notices.

---

**Made by TKJ-Team-SMKN1.**
