<a href="https://github.com/birdrides/mockingbird"><p align="left">
  <img src="https://github.com/birdrides/mockingbird/wiki/images/Home/mockingbird-logo-horizontal.png" alt="Mockingbird - Swift Mocking Framework" width="512">
</p></a>

Mockingbird is a Swift mocking framework that lets you throw away your hand-written mocks and write clean, readable tests.

## Expansive Coverage of Swift

A custom parsing pipeline allows Mockingbird to handle nearly all features of Swift without any code modifications or impact to build times.

- [[What parts of Swift does Mockingbird support?]]
- [[How fast is Mockingbird?|Performance]]
- [[Do I have to modify my production code to use Mockingbird?]]
- [[Will Swift ever include first-class support for mocking?|Elephant in the Room]]

## Seamless Xcode Integration

Mockingbird comes with a command line tool to configure projects within seconds. Once added, Mockingbird automatically detect sources and dependencies without relying on brittle configuration files.

- [How do I set up Mockingbird the easy way?](https://github.com/birdrides/mockingbird#setup)
- [[Can I manually integrate Mockingbird into my project?|Manual Setup]]
- [[Does Mockingbird require me to manage configuration files or build phases?]]
- [[How do I exclude certain files from being mocked?]]

## Convenient Testing API

Although Mockingbird takes some inspiration from [Mockito](https://site.mockito.org), the syntax was designed from the ground up for Swift. The framework features a BDD-style testing API that is consistent and easy to use.

- [[What kind of errors does Mockingbird emit for test failures?]]
- [[Do I need to write boilerplate for methods with non-primitive argument types?]]
- [[Why the squiggly arrow stubbing operator?]]
- [[Is there support for relaxed mocks that return default values?]]
- [[Why does Mockingbird not support partial mocks / spies?]]