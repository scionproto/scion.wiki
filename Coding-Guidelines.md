# Python
In order to create a coherent code base, we decided to follow the [Google Style Guide for Python](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html).

It is also recommended to run [PyLint](http://www.pylint.org/) over your code. There are PyLint plugins for probably every major IDE/Editor. I myself use the [PyDev](http://pydev.org/) plugin for Eclipse that comes with PyLint pre-configured. PyLint tends to be more rigorous than the Google Style Guide, so use your own judgement whether to follow a recommendation. Ideally you should aim for a PyLint rating >= 9 for your code.

# Go
Generally the code should be formatted with `gofmt` (checked by CI)

Max line width: 100 (check by CI via `lll`)

## Structure
Files should be structured as follows:
1. package declaration
2. import block
3. const block
4. var block
5. main method and everything that is called from it in order of calling
6. type declarations as described below

For each non-interface type we have the following structure:
1. interface implementation assertions (if applicable)
2. type declaration
3. constructor(s) for the type
4. type methods
5. anything else (in order of appearance in above code)

### Imports (checked by CI)
Imports are grouped (separated by empty line) in the following order: 
* standard lib
* thirdparty packages 
* our packages

Within each group the imports are alphabetically sorted.

### Function declaration over multiple lines
If a function declaration uses more than 1 line the first line should be empty:
```go
func usingMultipleLines(
	args string) error {

	// start the code here
}
```
## Naming
Code must adhere to [golang codereview comments](https://github.com/golang/go/wiki/CodeReviewComments#initialisms) for initialisms.

### Abbreviations
For variable names common abbreviations should be preferred to full names, if they are clear from the context, or used across the codebase.
Examples:
* `Seg` instead of `Segment`
* `Msger` instead of `Messenger`
* `Sync` instead of `Synchronization`

## Specialities
goroutines should always call `defer log.LogPanicAndExit()` as a first statement. (checked by CI)

## Logging
* Make sure you use the scion logging, i.e. import `"github.com/scionproto/scion/go/lib/log"`
* Do not use `log.Root().New(...)` use New directly: `log.New(...)`
* Keys should be snake case; use `log.Debug("msg", "some_key", "foo")` instead of `log.Debug("msg", "someKey", "foo")` or other variants
* Try to not repeat key-value pairs in logging calls that are close-by; derive a new logging context instead (e.g., if multiple logging calls refer to a `"request"` for `"Foo"`, create a sublogger with this context by calling `newLogger = parentLogger.New("request", "Foo")` and then use `newLogger.Debug("x")`)
* If multiple logging lines need to be correlated for debugging, consider adding a debugging ID to them via `util.GetDebugID`. Usually this is done together with the sub-logger pattern in the previous bullet.
* An empty `log.New()` has no impact and should be omitted.

## Error messages
Error strings should not be capitalized (unless beginning with proper nouns or acronyms) or end with punctuation, since they are usually printed following other context. For more details see: [golang code review error-strings](https://github.com/golang/go/wiki/CodeReviewComments#error-strings)

## Metrics
For metrics implementation, see https://github.com/scionproto/scion/blob/master/doc/Metrics.md