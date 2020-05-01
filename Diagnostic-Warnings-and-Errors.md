## Diagnostic Warnings

The generator can output diagnostic warnings that integrate with Xcode’s buildtime issues. Specify diagnostic types that should be included in the `--diagnostics` generator option.

| Diagnostic | Description |
| --- | --- |
| `all` | Emit all diagnostic warnings. |
| `not-mockable` | Warn when skipping declarations that cannot be mocked. |
| `undefined-type` | Warn on external types not defined in a supporting source file. |
| `type-inference` | Warn when skipping complex property assignments in class mocks. |