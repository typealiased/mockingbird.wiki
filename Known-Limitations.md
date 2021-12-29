Known limitations of Mockingbird either due to Swift limitations or because the feature has not yet been implemented.

- ✅ = Supported
- ✴️ = Not implemented
- ❌ = Unsupported due to Swift limitations

_(Empty entries indicate that the feature is not applicable for the given mock type.)_

|  | Swift Protocols | Swift Classes | @objc Swift Classes | Obj-C Objects |
| --- | --- | --- | --- | --- |
| Swift Extension w/ Method | ❌ | ❌ | ❌ | ❌ |
| Swift Extension w/ Property | ❌ | ❌ | ❌ | ❌ |
| Obj-C Extension w/ Method | ❌ | ❌ | ❌ | ✅ |
| Obj-C Extension w/ Property | ❌ | ❌ | ❌ | ✅ |
| | | | |
| Static Methods | ✅ | ✅ | ✴️ | ✴️ |
| Static Properties | ✅ | ✅ | ✴️ | ✴️ |
| Static Subscripts | ✴️ | ✴️ | ✴️ |  |
| | | | |
| Parameterless Initialization | ✅ | ❌ | ✅ | ✅ |
| Superclass Forwarding |   | ✅ | ✅ |   |
| Partial Mocks on Generic Types | ✴️ | ✴️ | ✴️ |   |
| | | | |
| Obj-C Dynamic Properties |   |   |   | ✴️ |
| | | | |
| Swift Final Keyword |   | ❌ | ✅ |   |
| Swift Unavailable Method | ✴️ | ✴️ | ✴️ |   |
| Swift Unavailable Property | ✴️ | ✴️ | ✴️ |   |
| | | | |
| Swift Async Method | ✴️ | ✴️ |   |   |
| Swift Actors | ✴️ | ✴️ |   |   |