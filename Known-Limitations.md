Known limitations of Mockingbird either due to Swift limitations or because the feature has not yet been implemented.

- ✅ = Supported
- ✴️ = Not implemented
- ❌ = Unsupported due to Swift limitations

|  | Swift Protocols | Swift Classes | Swift NSObjects | Obj-C Objects |
| --- | --- | --- | --- | --- |
| Swift Extension w/ Method | ❌ | ❌ | ❌ | ❌ |
| Swift Extension w/ Property | ❌ | ❌ | ❌ | ❌ |
| Obj-C Extension w/ Method | ❌ | ❌ | ❌ | ✅ |
| Obj-C Extension w/ Property | ❌ | ❌ | ❌ | ✅ |
| | | | |
| Static Methods | ✅ | ✅ | ✴️ | ✴️ |
| Static Properties | ✅ | ✅ | ✴️ | ✴️ |
| Static Subscripts | ✴️ | ✴️ | ✴️ | N/A |
| | | | |
| Superclass Forwarding | N/A | ✅ | ✅ | N/A |
| | | | |
| Obj-C Dynamic Properties | N/A | N/A | N/A | ✴️ |
| | | | |
| Swift Final Keyword | N/A | ❌ | ✅ | N/A |
| Swift Unavailable Method | ✴️ | ✴️ | ✴️ | N/A |
| Swift Unavailable Property | ✴️ | ✴️ | ✴️ | N/A |