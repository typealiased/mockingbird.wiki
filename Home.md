<a href="https://github.com/birdrides/mockingbird"><p align="left">
  <img src="https://github.com/birdrides/mockingbird/wiki/images/Home/mockingbird-logo-horizontal.png" alt="Mockingbird - Swift Mocking Framework" width="512">
</p></a>

Mockingbird is a Swift mocking framework that lets you throw away your hand-written mocks and write clean, readable tests.

Read more about Mockingbird’s [[design principles and motivations|Design-Principles-and-Motivations]].

## Expansive Coverage of Swift

A custom parsing pipeline allows Mockingbird to handle nearly all features of Swift without any code modifications and minimal impact to build times.

- [[What parts of Swift does Mockingbird support?|Elephant-in-the-Room#comparison-table]]
- [[How fast is Mockingbird?|Performance]]
- [[Will Swift ever include first-class support for mocking?|Elephant in the Room#waiting-for-first-class-mocking-support-in-swift]]

## Seamless Xcode Integration

Mockingbird comes with a command line tool to configure projects within seconds. Once added, Mockingbird automatically detect sources and dependencies without relying on brittle configuration files.

- [How do I set up Mockingbird the easy way?](https://github.com/birdrides/mockingbird#setup)
- [[Can I manually integrate Mockingbird into my project?|Manual Setup]]
- [[Does Mockingbird require me to manage configuration files or build phases?|Design-Principles-and-Motivations#principle-1-automate-all-the-things]]

## Convenient Testing API

Although Mockingbird takes some inspiration from [Mockito](https://site.mockito.org), the syntax was designed from the ground up for Swift. The framework features a BDD-style testing API that is consistent and easy to use.

- [[What kind of errors does Mockingbird emit for test failures?|Diagnostic-Warnings-and-Errors]]
- [[Do I need to write boilerplate for methods with non-primitive parameter types?|Design-Principles-and-Motivations#principle-3-small-details-matter]]
- [[What’s with the squiggly arrow stubbing operator?|Opinionated-Design-Choices#one-operator-to-rule-them-all]]