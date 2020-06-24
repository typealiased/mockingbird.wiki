Mockingbird relies on parsing source files to generate mocked methods and properties. However, external types defined outside of your project such as in a system framework or CocoaPods dependency cannot be parsed directly.

Supporting source files allow you to provide external sources to the generator so that it can resolve inherited methods and properties correctly. Note that it does not allow you to [[generate mocks for external types|Mocking-External-Types]].

### Starter Pack

Download the starter supporting source files for basic compatibility with the Swift standard library and common system frameworks. Note that supporting source files should not be imported into Xcode or added to any targets.

```console
$ cd /path/to/project
$ mockingbird download starter-pack
```

### Adding Files

Add supporting source files whenever a type inherits from an external type. For example, the protocol `BirdBrain` cannot be mocked because it inherits from the external type `StorageDelegate` defined in `StorageFramework`.

```swift
// Defined in `StorageFramework`
public protocol StorageDelegate: AnyObject {
  func store(item: Any)
}

// Defined in `BirdApp`
protocol BirdBrain: StorageDelegate {}
```

In order to generate a mock for `BirdBrain`, the definition for `StorageDelegate` should be copied into a supporting source file. A good place might be `MockingbirdSupport/StorageFramework/StorageDelegate.swift`. File names are arbitrary, but the parent directory must have the same name as the module declaring the external type.

```swift
// Copied into `MockingbirdSupport/StorageFramework/StorageDelegate.swift`
public protocol StorageDelegate: AnyObject {
  func store(item: Any)
}
```

Because Mockingbird now knows about `StorageDelegate` and the method `store(item:)` that it declares, `BirdBrain` and any other types that inherit from `StorageDelegate` are now mockable.