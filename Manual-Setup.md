## Integration Tips

### Pin the Binary

For consistent versioning, consider pinning the CLI such as by checking the binary into your repository or downloading it from an artifact provider. Mockingbird releases are on a 1 month cadence which means that binaries do not change very often.

- **CocoaPods:** Use the binary downloaded as part of the pod install process under `Pods/MockingbirdFramework/mockingbird`
- **Carthage:** Check the binary into your repository or run `make download` in `Carthage/Checkouts/mockingbird` whenever resolving Carthage dependencies
- **Swift Package Manager:** Check the binary into your repository

To use a specific binary to generate mocks, edit the installed build phase or run the install command from the checked-in binary, e.g. `$ /path/to/mockingbird install`.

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