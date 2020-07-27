Let’s address the “elephant in the room”: What alternatives are there to Mockingbird and how do they compare? This analysis is designed to be as objective as possible; please send me a message if something seems off the mark.

## Waiting for First-Class Mocking Support in Swift

Swift does not provide an equivalent to `NSProxy`, which would allow for mocking frameworks that don’t require code generation. The closest analogue as of Swift 5 is `@dynamicCallable` and `@dynamicMemberLookup`, both of which were authored by [Chris Lattner](https://en.wikipedia.org/wiki/Chris_Lattner). 

In a [later discussion](https://forums.swift.org/t/introduce-dynamic-member-fulfillment-of-protocols/13205/6) on extending `@dynamicMemberLookup` to behave more similarly to `NSProxy`, Lattner indicated that such a feature in Swift was not worth the tradeoff:

> This was suggested and I specifically considered this and pushed back on this during the review process. [...] It also doesn't (IMO) provide enough benefit to be worth the compiler complexity that it would produce, in terms of generated thunks. I agree that this is something we "could" do, but as others have asked for, I'd love to see evidence of specific reasons we "should" do this.

Based on Lattner’s response, it seems unlikely that Swift will gain powerful enough reflection APIs to support a first-class mocking solution anytime soon.

## Other Third-Party Mocking Frameworks

### Feature Comparison

Using a mock generator with a testing framework seems to make [the most sense](#types-of-mocking-frameworks) given the value provided to developers versus the cost needed to integrate and maintain the framework. As such, we will only compare this type of mocking framework below:

- ✅ = Full support
- ✴️ = Partial support (significant known limitations or issues)
- ❌ = No support

Hover over or long press items marked with † for additional information.

|  | Mockingbird | Cuckoo | SwiftyMocky |
| --- | --- | --- | --- |
| Protocol Mocks | ✅ | ✅ | ✅ |
| Class Mocks | ✅ | ✅ | ❌ |
| Partial Mocks (Spy) | [❌*](# "Intentional omission, see Opinionated Design Choices for more information") | ✅ | ❌ |
| Objective-C Mocks | [❌†](# "Unable to mock types written in Objective-C") | ✅ | [❌†](# "Unable to mock types written in Objective-C") |
| | | | |
| Protocol Inheritance | ✅ | ✅ | ✅ |
| Class Inheritance | ✅ | ✅ | ❌ |
| External Type Inheritance | ✅ | ❌ | ❌ |
| | | | |
| Mock Methods | ✅ | ✅ | ✅ |
| Mock Properties | ✅ | ✅ | ✅ |
| Mock Static Methods | ✅ | ❌ | ✅ |
| Mock Static Properties | ✅ | ❌ | ✅ |
| Mock Subscripts | ✅ | ❌ | ✅ |
| | | | |
| Stub Returning Value | ✅ | ✅ | ✅ |
| Stub Throwing Errors | ✅ | ✅ | ✅ |
| Stub Parameterized Implementation | ✅ | ✅ | ✅ |
| Stub Variadic Parameters | ✅ | ❌ | ❌ |
| Stub Inout Parameters | ✅ | ❌ | ✅ |
| Stub Sequence of Values | ✅ | ✅ | ✅ |
| | | | |
| Protocol Level Generics | ✅ | [✴️†](# "Issues with class constrained protocols, associated types, generic where clauses, and inheritance") | [✴️†](# "Issues with class constrained protocols, associated types, generic where clauses, and inheritance") |
| Class Level Generics | ✅ | [✴️†](# "Issues with inherited type specialization") | ❌ |
| Function Level Generics | ✅ | ✅ | ✅ |
| Subscript Generics | ✅ | ❌ | ✅ |
| | | | |
| Nested Classes | ✅ | ❌ | ❌ |
| Type Aliasing | ✅ | ✅ | ✅ |
| Fully-Qualified Type References | ✅ | [❌†](# "Generates ambiguous type references for imported types that can result in compilation errors") | [❌†](# "Generates ambiguous type references for imported types that can result in compilation errors") |
| Compilation Conditions | ✅ | ❌ | ❌ |
| | | | |
| Exact Value Argument Matching | ✅ | ✅ | ✅ |
| Wildcard Value Argument Matching | ✅ | ✅ | ✅ |
| | | | |
| Relaxed Stubbing / Default Values | ✅ | [✴️†](# "Unable to register default values for generic types with wildcard specializations") | ❌ |
| In Order Verification | ✅ | ❌ | ❌ |
| Asynchronous Verification | ✅ | ❌ | ❌ |
| Thread-Safe Testing | ✅ | ❌ | ❌ |
| Argument Capturing | ✅ | ✅ | ✅ |
| | | | |
| Automatic Source File Discovery | ✅ | ❌ | ❌ |
| Source File Exclusion | ✅ | ✅ | ✅ |
| Generated Output Caching | ✅ | [✅†](# "Relies on specifying all source files as inputs to the Run Script Phase") | [✅†](# "Relies on specifying all source files as inputs to the Run Script Phase") |

\* See [[Opinionated Design Choices|Opinionated Design Choices]] for more information

### Types of Mocking Frameworks

Mocking frameworks for Swift can vary significantly in scope and features. To disambiguate the space, we define three distinct categories.

1. [Toolkits for Hand-Writing Mocks](#toolkits-for-hand-writing-mocks)
2. [Standalone Mock Generators](#standalone-mock-generators)
3. [Mock Generators with a Testing Framework](#mock-generators-with-a-testing-framework)

### Toolkits for Hand-Writing Mocks

Mocks are hand-written, but some boilerplate such as storing the number of invocations or the arguments received are abstracted into a helper provided by the framework.

#### Benefits

- Lightweight mocking framework with few or no dependencies
- Lack of code generation makes it very easy to integrate into projects

#### Drawbacks

- Mocks require boilerplate and must be written by hand
- Mocks can break when modifying the original mocked types
- Developers must correctly call the framework in each mock implementation

#### Examples

- Mockit
- InstantMock

### Standalone Mock Generators

Mocks are generated with implementations that use properties to store data about received invocations. Another testing framework such as `XCTest` or `Quick` is then used to assert expectations.

#### Benefits

- Eliminates the need to write mocks by hand
- Developers can use a testing framework that they are familiar with
- Lowers the barrier to entry for testing and can result in developers writing more tests

#### Drawbacks

- Using uniquely named properties to store received invocations can result in cumbersome, non-“Swifty” testing code such as `XCTAssertEqual(myMock.invokedDataTaskWithRequestCompletionHandlerParameters.request, expectedRequest)`
- General purpose testing frameworks like `XCTest` do not provide commonly used APIs found in mocking frameworks
- Initial project setup can be non-trivial
- Depending on the generator, build and compile times may increase

#### Examples

- Sean Henry’s “Swift Mock Generator Xcode Source Editor Extension”
- Mockolo

### Mock Generators with a Testing Framework

Mocks are generated with implementations that use a custom testing framework to store data about received invocations and verify expectations.

#### Benefits

- Eliminates the need to write mocks by hand
- Abstracts away testing boilerplate into clear and expressive APIs for mocking, stubbing, and verification
- Lowers the barrier to entry for testing and can result in developers writing more tests

#### Drawbacks

- Initial project setup can be non-trivial
- Depending on the generator, build and compile times may increase
- There is a learning curve and additional complexity when using a custom testing framework

#### Examples

- Mockingbird
- Cuckoo
- SwiftyMocky