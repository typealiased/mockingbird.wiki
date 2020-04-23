## Adding a new SPM dependency

This really ought to be automated, but for now it is not.

1. Add to `Package.swift` and uncomment `.library(name: "MockingbirdGenerator")`
2. Run `$ swift package generate-xcodeproj`
3. Comment out `.library(name: "MockingbirdGenerator")`
4. Clean up folder references and add `Xcode/XCConfigs` as a group
5. Update macOS min target for global Mockingbird project and remove overridden defaults in `MockingbirdCli`, `MockingbirdGenerator`, `MockingbirdFramework`, and `XcodeProj`
6. Add Xcode configs to Debug and Release configurations
7. Set `TARGET_NAME` user-defined build setting to `Mockingbird` for the `MockingbirdFramework` target
8. Update the SwiftSyntax module map to `Xcode/GeneratedModuleMap/_CSwiftSyntax/module.modulemap` in `OTHER_SWIFT_FLAGS` and `HEADER_SEARCH_PATHS`
9. Re-install the Mockingbird CLI onto `MockingbirdTests` and edit the build phase to point to `${BUILT_PRODUCTS_DIR}/MockingbirdCli`
10. Add `MockingbirdTestsHost.h` as a public header file to the `MockingbirdTestsHost` target