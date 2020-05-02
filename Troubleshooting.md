Common problems and fixes. Need help? Join the [Slack channel](https://slofile.com/slack/birdopensource) or
[file an issue](https://github.com/birdrides/mockingbird/issues/new/choose).

## Mocks don’t exist or are out of date 

Mocks are generated when the test target is built and run. Run tests once and check that generated mock files appear in `$(SRCROOT)/MockingbirdMocks` and are not empty. If nothing is generated or the files contain no mocks then something is wrong with the installation. See [[Debugging the Generator|Debugging-the-Generator]] for more information.

## Generated mock does not compile

Ensure that the project has [supporting source files](#supporting-source-files). Common compiler errors from not having supporting source files:

- `MyTypeMock` does not conform to protocol `NSObjectProtocol`
- Superclass must appear first in the inheritance clause
- `Type` can only be used as a generic constraint because it has `Self` or associated type requirements

If there are supporting source files and the error is related to inheritance, you may need to add a new supporting source file with definitions for the inherited type.

If the issue is unrelated to inheritance, you may have found a [[generator bug|Debugging-the-Generator]]. If all else fails, [exclude the problematic source file](#excluding-files) and [file an issue](https://github.com/birdrides/mockingbird/issues/new/choose).

## Supporting source files do not compile

Supporting source files should not be imported into Xcode. If you want to use Xcode to add or modify supporting source files, make sure they are not added as sources to any targets.

## Mocks are not generated for external types in third-party frameworks or libraries

Please see [[Mocking External Types|Mocking External Types]] for details and best practices.

## Editor placeholder in source file warning

Generated mocks will contain the editor placeholder `__UnknownType__` for types that could not be inferred. Help the generator by adding [explicit type annotations](https://docs.swift.org/swift-book/ReferenceManual/Types.html#ID446) to the definition.

## Cannot call stubbing or verification functions

Ensure that Mockingbird is imported at the top of the test file.

## Expression type is ambiguous without more context error

This usually happens when trying to stub or verify a mock that was explicitly coerced into its supertype. Make sure the variable storing the mock has the concrete mock type, e.g. `MyTypeMock` instead of `MyType`.

## Tests crash with an unable to load framework, image not found error

Link Mockingbird and ensure that it’s included in the test bundle by [[adding it to the Copy Files build phase|Linking Test Targets]].

## Unable to stub or verify methods with parameters

Ensure that all parameter types explicitly conform to `Equatable` or work when compared by reference. Note that `struct` types that implicitly conform to `Equatable` have undefined behavior. Use a wildcard [argument matcher](https://github.com/birdrides/mockingbird#argument-matching) such as `any()` or `any(where:)` to match non-equatable or implicitly equatable types.