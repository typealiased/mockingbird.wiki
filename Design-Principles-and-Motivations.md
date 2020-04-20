Although Swift has come a long way since its debut in 2014, tests largely still rely on “artisanal” hand-written mocks swimming in boilerplate and coupled to production code. Mockingbird aims to change this by providing an automated solution that is easy to set up, low maintenance, and mostly Just Works™.

## Principle #1: Automate All The Things

Anything that can be automated (probably) should be automated. Mockingbird tries to eliminate error-prone parts of the process by being slightly smarter in various ways.

- Mockingbird uses the Xcode project to determine sources instead of manually-created lists of files that break when refactoring.
- The CLI installer can configure a test target to start generating mocks within seconds.
- Mockingbird’s parser is very robust and does not rely on developers annotating production code in order to generate valid mocks.

## Principle #2: Make it Super Fast

The time it takes to build and test a target is the effective “speed of light” during development and plays a big role in productivity. Mockingbird uses an optimized code generation pipeline to minimize its overhead.

- Mockingbird’s custom SourceKit interface only parses what is needed to generate mocks.
- Smart per-module and per-project caching allows for quicker subsequent test runs.
- Highly parallelized operation structure makes Mockingbird [[over 35x faster|Performance]] than similar frameworks on a 3,000 protocol benchmark.

## Principle #3: Small Details Matter

Mockingbird tries to streamline the overall developer experience with a little bit of polish here and there.

- Methods with custom parameter types can be stubbed and verified out-of-the-box without any boilerplate.
- Mockingbird’s invocation syntax is consistent between stubbing and verification.
- Tests missing a stubbed return value fail gracefully rather than crashing all running tests.
- Mock objects and framework APIs are thread-safe.
- All generated code is properly formatted and human-readable.