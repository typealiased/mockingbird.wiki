## Examine the Build Logs

Open the Xcode report navigator and select the Build entry for the most recent test run.

<p><img src="https://github.com/birdrides/mockingbird/wiki/images/Debugging-the-Generator/project-navigator.png" alt="Xcode project navigator" width="405"></p>

Find the log message for `Run custom shell script 'Generate Mockingbird Mocks'` and check for any relevant warnings or errors.

[[images/Debugging-the-Generator/build-logs.png]]

## Check the Configured Build Phase

Open the Build Settings for the test target and expand the build phase named “Generate Mockingbird Mocks.” To increase the log verbosity, specify `--verbose`, making sure to include the preceding `\` on the line above. You can also specify `--diagnostics all` to output all [[generator diagnostic warnings|Diagnostic Warnings and Errors#diagnostic-warnings]].

[[images/Debugging-the-Generator/add-verbose.png]]