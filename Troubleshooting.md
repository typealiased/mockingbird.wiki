Common problems and fixes. Need help? Join the [Slack channel](https://slofile.com/slack/birdopensource) or
[file an issue](https://github.com/birdrides/mockingbird/issues/new/choose).

## Mocks don’t exist or are out of date 

Mocks are generated when the test target is built. Build for testing (⇧⌘U) or run any test case (⌘U) and check that generated mock files appear in `$(SRCROOT)/MockingbirdMocks` and are not empty. If nothing is generated or the files contain no mocks then something is wrong with the installation. See [[Debugging the Generator|Debugging-the-Generator]] for more information.

## Compiler error in generated mock file

You may have found a (rare) generator bug. Try [[debugging the generator|Debugging the Generator]], [excluding the problematic source file](#excluding-files), or [filing an issue](https://github.com/birdrides/mockingbird/issues/new/choose).

## Supporting source files do not compile

Supporting source files should not be imported into Xcode. If you want to use Xcode to add or modify supporting source files, make sure they are not added as sources to any targets.

## Mocks are not generated for external types in third-party frameworks or libraries

Please see [[Mocking External Types|Mocking External Types]] for details and best practices.

## Trying to mock a type shows a compiler error

The most common issue is not having a [[supporting source file|Supporting Source Files]] for an external type that the mock inherits. See [[Diagnostic Warnings and Errors|Diagnostic-Warnings-and-Errors#compile-time-generator-errors]] for a complete list of errors and how to resolve them.

## Cannot call stubbing or verification functions

Ensure that Mockingbird is imported at the top of the test file.

## Expression type is ambiguous without more context error

This usually happens when trying to stub or verify a mock that was explicitly coerced into its supertype. Make sure the variable storing the mock has the concrete mock type, e.g. `MyTypeMock` instead of `MyType`.

## Tests crash with an unable to load framework, image not found error

Link Mockingbird and ensure that it’s included in the test bundle by [[adding it to the Copy Files build phase|Linking Test Targets]].

## Unable to stub or verify methods with parameters

Ensure that all parameter types explicitly conform to `Equatable` or work when compared by reference. Note that `struct` types that implicitly conform to `Equatable` have undefined behavior. Use a wildcard [argument matcher](https://github.com/birdrides/mockingbird#argument-matching) such as `any()` or `any(where:)` to match non-equatable or implicitly equatable types.