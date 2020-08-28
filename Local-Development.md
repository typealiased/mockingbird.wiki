Various workflows for making local changes to the Mockingbird source code. This page is a work in progress.

## Environment Setup

1. Run `$ make setup-project` to resolve SPM dependencies and load preset Xcode schemes
2. Open `Mockingbird.xcodeproj` in Xcode 11.4.0 or higher

## Building the CLI or Framework from Source

1. Ensure the environment is set up, if not run `$ make setup-project`
2. Run `$ make build-release` which produces unsigned portable builds of the CLI and framework at `./Mockingbird.zip`

## Adding an End-to-End Test Case

If you’ve modified the generator, you very likely should add an end-to-end test case.

1. Add a new file to the `MockingbirdTestHosts` target containing the code that should be parsed by the generator
  - If the end-to-end test requires testing cross-module inheritance, add the file to `MockingbirdModuleTestsHosts` instead.
2. Create a verification file in the `MockingbirdTests` target under the `E2E` group.
  - To assert that a mockable declaration was generated, constrain the concrete mock type to a protocol with the expected declaration. See existing tests for examples.
  - To assert that a declaration was _not_ generated, extend the concrete mock type and include a stub of the non-mockable declaration.

## Adding a New SPM Dependency

This really ought to be automated, but for now it is not. (We shouldn’t be adding new dependencies frequently anyway.)

1. Add to `Package.swift` and uncomment `.library(name: "MockingbirdGenerator")`
2. Run `$ swift package generate-xcodeproj && make setup-project`
3. Comment out `.library(name: "MockingbirdGenerator")`
4. Clean up folder references and add `Xcode/XCConfigs` as a group
5. Update macOS min target for global Mockingbird project to 10.14 and `XcodeProj`
6. Add Xcode configs to Debug and Release configurations
7. Set `TARGET_NAME` user-defined build setting to `Mockingbird` for the `MockingbirdFramework` target
8. Re-install the Mockingbird CLI onto `MockingbirdTests` and edit the build phase to point to `${BUILT_PRODUCTS_DIR}/MockingbirdCli` and add the `MockingbirdCli` product to `MockingbirdTests` dependencies
- `$ mockingbird install --target MockingbirdTests --source MockingbirdTestsHost --loglevel verbose --verbose --disable-cache`
9. Add `MockingbirdTestsHost.h` as a public header file to the `MockingbirdTestsHost` target
10. Add a `Generate Embedded Dylibs` Run Script Phase to `MockingbirdCli` before the `Compile Sources` phase
- Contents: `"${SRCROOT}/Scripts/generate-resource-file.sh" "${SCRIPT_INPUT_FILE_0}" "${SCRIPT_OUTPUT_FILE_0}" 'swiftSyntaxParserDylib'`
- Input File: `$(SRCROOT)/MockingbirdCli/Libraries/lib_InternalSwiftSyntaxParser.dylib`
- Output File: `$(SRCROOT)/MockingbirdCli/Libraries/SwiftSyntaxParserDylib.generated.swift`