## Pin the Binary

Pinning the CLI binary is important to ensure version compatibility between the runtime framework and generated code. By default, Mockingbird uses the global binary from the environment `$PATH` when configuring targets and generating mocks. To use a specific binary, simply modify the Run Script build phase for each target by replacing `mockingbird generate` with `/path/to/mockingbird generate`.

- **CocoaPods:** Mockingbird automatically downloads the correct binary as part of the pod install process under `Pods/MockingbirdFramework/mockingbird`.
- **Carthage / Swift Package Manager / other:** Check the binary into your repository.

## CI Safe Binaries

Certain environments restrict write access to system folders used by Mockingbird such as `/var/tmp`. For fully hermetic builds, you can use the release flavors marked as “CI safe.” Note that when pinning CI safe binaries, you should always keep them in a versioned directory, e.g. `Vendor/Mockingbird/bin/0.15.0/mockingbird`.

## Source Control Exclusion

For most projects, we recommend excluding the following generated code, assets, and caches from source control to prevent merge conflicts.

- `*.generated.swift` (generated mocks)
- `**/*.xcodeproj/MockingbirdCache/` (cache metadata for Xcode builds)
- `.mockingbird/` (cache metadata for non-Xcode builds)
- `lib _InternalSwiftSyntaxParser.dylib` (for pinned CI safe binaries)