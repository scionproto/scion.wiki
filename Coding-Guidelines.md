# Python
In order to create a coherent code base, we decided to follow the [Google Style Guide for Python](https://google-styleguide.googlecode.com/svn/trunk/pyguide.html).

It is also recommended to run [PyLint](http://www.pylint.org/) over your code. There are PyLint plugins for probably every major IDE/Editor. I myself use the [PyDev](http://pydev.org/) plugin for Eclipse that comes with PyLint pre-configured. PyLint tends to be more rigorous than the Google Style Guide, so use your own judgement whether to follow a recommendation. Ideally you should aim for a PyLint rating >= 9 for your code.

# Go
Generally the code should be formatted with `gofmt`

Max line width: 100

## Structure
Files should be structured as follows:
1. package declaration
2. import block
3. const block
4. var block
5. main method and everything that is called from it in order of calling
6. type declarations as described below

For each type(struct/interface) we have the following structure:
1. interface implementation assertions (not relevant here)
2. type declaration
3. constructor(s) for the type
4. type methods
5. anything else (in order of appearance in above code)


## Specialities
goroutines should always call `log.LogPanicAndExit()` as a first statement.
