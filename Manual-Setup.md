## Generating Mocks on Test Target Compilation

This is the recommended approach for manually setting up Mockingbird and is what `mockingbird install` does under the hood. In most cases you should be using the installer, but please [file an issue](https://github.com/birdrides/mockingbird/issues/new/choose) if you have a specific use case that the installer doesn’t handle.

### 1. Add build phase to generate mocks

First, add a new Run Script Phase to your unit test target before the Compile Sources phase. Specify the source targets that should generate mocks as arguments and include other [generator options](https://github.com/birdrides/mockingbird#generate) as needed.

```bash
set -e

# Specify the source targets that should generate mocks
mockingbird generate --targets Bird BirdManagers
```

### 2. Include generated mock files

Run any test to generate the initial `.generated.swift` mock files. By default, Mockingbird will output mock files for each source target into the `$(SRCROOT)/MockingbirdMocks` directory. Add all generated mock files to your unit test target sources.

### 3. Enforce build phase ordering

This step is optional but highly recommended. For parallelized builds, Xcode will run the generate mocks build phase asynchronously to compiling the unit test target. This can lead to a race condition and build failures if source compilation starts before the mock files are generated.

To guarantee that mock generation happens before source compilation, add a new Run Script Phase to your test target **before** the generate mocks Run Script Phase.

```bash
# Simple cache buster
echo $RANDOM > '/tmp/mockingbird-cache-buster'
```

Then add `/tmp/mockingbird-cache-buster` to the _output_ files of the cache buster Run Script Phase.

[[images/Manual-Setup/clean-mockingbird-mocks.png]]

Next, modify the generate mocks Run Script Phase to include the following after the `mockingbird generate` call:

```bash
# Set up the cache buster for the next build
rm -f '/tmp/mockingbird-cache-buster'
```

Make sure to add `/tmp/mockingbird-cache-buster` to the _input_ files of the generate mocks Run Script Phase.

Finally, add each generated mock file to the _output_ files of the generate mocks Run Script Phase. For example:

- `$(SRCROOT)/MockingbirdMocks/BirdMocks.generated.swift`
- `$(SRCROOT)/MockingbirdMocks/BirdManagersMocks.generated.swift`

[[images/Manual-Setup/generate-mockingbird-mocks.png]]

## Generating Mocks on Source Target Compilation

This is the easiest manual integration method, but disables optimizations that could cause slower builds for source targets.

First, add new Run Script Phases to each source target that should generate mocks. Include other [generator options](https://github.com/birdrides/mockingbird#generate) as needed.

```bash
set -e

# Generate mocks for a source target
mockingbird generate
```

Build each source target to generate the `.generated.swift` mock files. By default Mockingbird will output mock files for each source target into the `$(SRCROOT)/MockingbirdMocks` directory. Finally, add each generated mock file to your test target sources.

## Generating Mocks for Non-Xcode Projects

Mockingbird 0.16 and later supports parsing a JSON project description instead of an `.xcodeproj` file. This is particularly useful for custom build systems that don’t rely on Xcode such as Buck or Bazel. The JSON project description should contain both source and test targets and is compatible with the output from `$ swift package describe --type JSON`.

```json
{
  "targets": [
    {
      "name": "MyLibrary",
      "type": "library",
      "path": "/path/to/my-library",
      "dependencies": [],
      "sources": [
        "SourceFileA.swift",
        "SourceFileB.swift"
      ]
    },
    {
      "name": "MyOtherLibrary",
      "type": "library",
      "path": "/path/to/my-other-library",
      "dependencies": [
        "MyLibrary"
      ],
      "sources": [
        "SourceFileA.swift",
        "SourceFileB.swift"
      ]
    },
    {
      "name": "MyLibraryTests",
      "type": "test",
      "path": "/path/to/my-library-tests",
      "dependencies": [
        "MyLibrary"
      ],
      "sources": [
        "SourceFileA.swift",
        "SourceFileB.swift"
      ]
    }
  ]
}
```

To use a project description when running the generator, provide it as a file path in the `--project` option and optionally provide a host test target with the `--testbundle` option to enable [thunk stubs](https://github.com/birdrides/mockingbird#thunk-stubs).

```console
mockingbird generate \
  --target MyLibrary \
  --testbundle MyLibraryTests \
  --project /path/to/project-desc.json
```