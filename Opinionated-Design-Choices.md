A random collection of (potentially controversial) design choices in the framework.

## One Operator to Rule Them All

The `~>` infix operator, also known as the stubbing operator, is used in Mockingbird to stub methods and properties.

```swift
given(bird.getName()) ~> "Ryan"
given(bird.getName()) ~> { throw BirdError.noName }
given(bird.setName(any())) ~> { print($0) }
```

When evaluating this syntax, we asked ourselves a few questions:

- First, how recognizable is the operator? Would a developer seeing Mockingbird for the first time be able to understand what’s going on?
  - Given that Swift uses `->` to declare a function result and popular frameworks such as ReactiveSwift provide `<~` as a binding operator, we’d expect developers to immediately grasp that it’s binding to an implementation or forwarding an invocation.
- Second, how well-justified is the operator versus `willReturn`, `willThrow`, `willDo`? Is it easier or more difficult to commit to memory?
  - Reducing multiple methods into a single operator should improve memorability, especially for less common variants like `willThrow` and `willDo`.
  - And as a bonus, the two character stubbing operator is a bit quicker to type out.
- Third, how likely is it to conflict with existing usages? Could the operator be confusing in projects that import or define similar operators?
  - An analysis of open source repositories on GitHub reveals that very few Swift code bases use this operator, likely because it is a [vestigial part](https://forums.swift.org/t/whats-the-deal-with-infix-operator/11612) of the Swift standard library.
  - Furthermore, based on the anecdata collected at Bird which uses ReactiveSwift, developers were not confused by the stubbing operator and feedback was largely positive.

Taking everything into account, we decided to go with the stubbing operator you see today.

## I Spy an Anti-Pattern

Partial mocks, or spies in Mockito terminology, allows mocks to forward certain invocations to a real instance of the object. Mockingbird does not support spies and there is no current plan to add that functionality.

Spies make tests harder to maintain by breaking the separation of what’s real and what’s mocked. As such, the net effect of spies tends to be negative in the long term. Justin Searls has more information about the problem with spies on his [Test Double wiki](https://github.com/testdouble/contributing-tests/wiki/Partial-Mock#why-are-they-problematic).

The freedom (or lack thereof) that frameworks give to developers has a tremendous impact on the code that’s written and eventually shipped. When designing Mockingbird, we wanted to be surgical about what APIs to include; we’ve discussed whether or not to add spies, default values, and even class mocks at one point or another. In this particular case, we’ve decided to discourage the use of spies by not providing an API for it at this time.