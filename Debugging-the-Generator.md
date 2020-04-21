## Examine the Build Logs

Open the Xcode report navigator and select the Build entry for the most recent test run.

<p><img src="https://github.com/birdrides/mockingbird/wiki/images/Debugging-the-Generator/project-navigator.png" alt="Xcode project navigator" width="405"></p>

Find the log message for `Run custom shell script 'Generate Mockingbird Mocks'` and check for any relevant warnings or errors.

[[images/Debugging-the-Generator/build-logs.png]]

## Increase the Log Verbosity

To increase the log verbosity, specify `--verbose` in the configured build phase.

[[images/Debugging-the-Generator/add-verbose.png]]