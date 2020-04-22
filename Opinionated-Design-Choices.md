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