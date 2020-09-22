Various workflows for making local changes to the Mockingbird source code. This page is a work in progress.

## Environment Setup

1. Run `$ make setup-project` to resolve SPM dependencies and load preset Xcode schemes
2. Open `Mockingbird.xcodeproj` in Xcode 11.4.0 or higher

## Building the CLI or Framework from Source

1. Ensure the environment is set up, if not run `$ make setup-project`
2. Run `$ make release` which produces an unsigned portable archive of the CLI and frameworks at `./Mockingbird.zip`

## Adding an End-to-End Test Case

If you’ve modified the generator, you very likely should add an end-to-end test case.

1. Add a new file to the `MockingbirdTestHosts` target containing the code that should be parsed by the generator
  - If the end-to-end test requires testing cross-module inheritance, add the file to `MockingbirdModuleTestsHosts` instead.
2. Create a verification file in the `MockingbirdTests` target under the `E2E` group.
  - To assert that a mockable declaration was generated, constrain the concrete mock type to a protocol with the expected declaration. See existing tests for examples.
  - To assert that a declaration was _not_ generated, extend the concrete mock type and include a stub of the non-mockable declaration.

## Adding new Mockingbird CLI Dependencies

1. Add the dependency using the Xcode SPM integration (File > Swift Packages > Add Package Dependency…)
2. Update the CLI Package manifest at `Sources/Package.swift`
3. Ensure releases still build by running `$ make release`