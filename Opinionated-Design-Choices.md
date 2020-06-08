A random collection of (potentially controversial) design choices in the framework.

## I Spy an Anti-Pattern

Partial mocks, or spies in Mockito terminology, allows mocks to forward certain invocations to a real instance of the object. Mockingbird does not support spies and there is no current plan to add that functionality.

Spies make tests harder to maintain by breaking the separation of what’s real and what’s mocked. As such, the net effect of spies tends to be negative in the long term. Justin Searls has more information about the problem with spies on his [Test Double wiki](https://github.com/testdouble/contributing-tests/wiki/Partial-Mock#why-are-they-problematic).

The freedom (or lack thereof) that frameworks give to developers has a tremendous impact on the code that’s written and eventually shipped. When designing Mockingbird, we wanted to be surgical about what APIs to include; we’ve discussed whether or not to add spies, default values, and even class mocks at one point or another. In this particular case, we’ve decided to discourage the use of spies by not providing an API for it at this time.