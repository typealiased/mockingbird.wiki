## Source Control Exclusion

For most projects, we recommend excluding the following generated code, assets, and caches from source control to prevent merge conflicts.

- `*.generated.swift` (generated mocks)
- `**/*.xcodeproj/MockingbirdCache/` (cache metadata for Xcode builds)
- `.mockingbird/` (cache metadata for non-Xcode builds)
- `lib_InternalSwiftSyntaxParser.dylib` (bundled SwiftSyntax dependency)

## Hermetic Builds

The CLI launcher (`./mockingbird`) uses release flavors marked as “CI safe” by default which hermetically unbundles dependencies into the containing directory instead of a global path. CI safe releases are recommended for all integrations, especially those that might run in an environment that restricts write access to system folders such as `/var/tmp`. Note that CI safe binaries should always be run from a versioned directory such as `bin/0.15.0/mockingbird` for forward compatibility with dependencies.