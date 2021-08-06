There are a number of options for manually integrating Mockingbird into your build system. At a high level you’ll need to reference the command line tool and run it whenever mocks should be generated.

## Step 1 - Reference the command line tool

<details>
<summary><b>Option A: Use the launcher (recommended)</b></summary>

Mockingbird comes with [a launcher](https://github.com/birdrides/mockingbird/blob/master/mockingbird) which is included in all supported package managers. If you don’t self-host the CLI, simply note the launcher path and continue to [Step 2](#step-2---run-the-generator):

- CocoaPods: `Pods/MockingbirdFramework/mockingbird generate ...`
- Carthage: `Carthage/Checkouts/mockingbird generate ...`
- Swift Package Manager:
```
DERIVED_DATA="$(echo "${OBJROOT}" | pcregrep -o1 '(/.*)/Build')"
REPO_PATH="${DERIVED_DATA}/SourcePackages/checkouts/mockingbird"
"${REPO_PATH}/mockingbird" generate ...
```

By default, the launcher will download the CLI from the [GitHub release artifacts](https://github.com/birdrides/mockingbird). If you self-host the CLI, you can specify a custom download URL in several different ways:

- If you run a fork of the repo: `REPO_URL=https://github.com/<org>/<repo> /path/to/mockingbird`
- If you host versioned artifacts in the format `${URL}/${VERSION}/Mockingbird[-cisafe].zip` then use `ARTIFACTS_URL=<url> /path/to/mockingbird`
- If you host artifacts under a custom scheme such as a signed URL: `ZIP_RELEASE_URL=<url> /path/to/mockingbird`

Mockingbird will always attempt to verify the downloaded CLI’s code signature against the Bird Rides, Inc. [designated requirements](https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/RequirementLang/RequirementLang.html) at `Codesigning/MockingbirdCli.dr`. To disable code signing checks, pass `VERIFY_SIGNATURES=0` to the launcher.

</details>

<details>
<summary><b>Option B: Check the CLI into source control</b></summary>

If using the launcher is not an option, a quick and dirty approach is to check the CLI binary into source control. This isn’t recommended as your repo size will increase every time you upgrade to a new version of Mockingbird. When using a “CI safe” flavored binary, you must place it in a versioned directory for forward compatibility, e.g. `VendorLib/Mockingbird/0.17.0/mockingbird`.

</details>

## Step 2 - Run the generator

<details>
<summary><b>Option A: Customize a test target preconfigured with <code>mockingbird install</code></b></summary>

Follow the [installation instructions](https://github.com/birdrides/mockingbird#installation). Then open the Build Phases for the configured test target and expand the `Generate Mockingbird Mocks` phase. The generator uses sane defaults, but you can pass various options to customize its behavior as needed. Please see the [available generator options](https://github.com/birdrides/mockingbird#generate) for more information.

</details>

<details>
<summary><b>Option B: Generate mocks when building test targets</b></summary>

Generating mocks when a test target is built is how `mockingbird install` sets up projects. In most cases you should be using the installer, but please [file an issue](https://github.com/birdrides/mockingbird/issues/new/choose) if you have a specific use case that the installer doesn’t handle.

### 1. Add build phase to generate mocks

First, add a new Run Script Phase to your unit test target before the Compile Sources phase. Specify the source targets that should generate mocks as arguments and include other [generator options](https://github.com/birdrides/mockingbird#generate) as needed.

```bash
set -e

# Specify the source targets that should generate mocks
/path/to/mockingbird generate --targets Bird BirdManagers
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

Build each source target to generate the `.generated.swift` mock files. By default Mockingbird will output mock files for each source target into the `$(SRCROOT)/MockingbirdMocks` directory. Finally, add each generated mock file to your test target sources.

</details>

<details>
<summary><b>Option C: Generate mocks for SPM and non-Xcode projects</b></summary>

Mockingbird 0.16 and later supports parsing a JSON project description instead of an `.xcodeproj` file. This is particularly useful for custom build systems that don’t rely on Xcode such as Buck or Bazel. The JSON project description should contain both source and test targets and is compatible with the output from `$ swift package describe --type JSON` as 0.17.

<details>
<summary><i>Example JSON project description.</i></summary>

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

</details>

You’ll have to run the generator as part of your workflow, likely from a helper script. To use a project description when running the generator, provide it as a file path in the `--project` option and optionally provide a host test target with the `--testbundle` option to enable [thunk stubs](https://github.com/birdrides/mockingbird#thunk-stubs).

```bash
/path/to/mockingbird generate \
  --target MyLibrary \
  --testbundle MyLibraryTests \
  --project /path/to/project-desc.json
```

</details>

<details>
<summary><b>Option D: Manually run the generator</b></summary>

The generator is a command line tool that be run manually or as part of a larger workflow. Simply call `/path/to/mockingbird generate ...` with the [available generator options](https://github.com/birdrides/mockingbird#generate).

</details>