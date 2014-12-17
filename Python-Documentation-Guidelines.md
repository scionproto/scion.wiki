# Documentation Framework

We use Sphinx for Python documentation in SCION.
[Sphinx](http://sphinx-doc.org/) is based on the [ReST markup
language](http://docutils.sourceforge.net/rst.html) and supports many useful
features for documentation purposes. If you want to see a good example of
Sphinx-based documentation, take a look at the [Python
documentation](https://docs.python.org/3/).

We use a Sphinx extension called
[Autodoc](http://sphinx-doc.org/ext/autodoc.html), which automatically extracts
information from docstrings in order to generate the documentation pages. Thus
in contrast to some other Sphinx-documented projects you may see, there is no
need to write the documentation in a separate file. However, there are separate
files (described in the [Repository Structure](#repo) section below) to control
the display of the documentation.

# Repository Structure <a name="repo"></a>

The `sphinx-doc/` folder contains all documentation-related files. In this
folder, you will find the Makefile for the documentation, which allows you to
generate the documentation by calling `make` followed by the output format
(most commonly HTML, so you would usually call `make html`). You will also find
`conf.py`, which holds various configuration parameters for Sphinx (such as
plugins, etc), and several folders whose names begin with an underscore, which
contain files related to generating the documentation in the proper format, as
well as the final output files. Finally, you'll find `index.rst` and some other
folders, which specify the contents and the structure of the documentation.

# Documentation Guidelines

This is the main part of the article describing the documentation guidelines for
the code you write as part of the SCION project. All [modules](#mod),
[classes](#class), and [functions](#func) should be documented. **Note: use the
documentation style described below, _not_ the style in Google's Python style
guide!**

All Sphinx documentation is enclosed in a pair of triple quotes (`"""`). The
general format used is

    """
    Brief description of one sentence.

    Longer description. This may be more than one sentence, and can also
    incorporate other directives such as warnings, notes, and code examples.
    """

One important style quirk to note is that indents in Sphinx are **3 spaces**,
not 4 as used in Python otherwise. Thus when you write documentation, you should
indent using 3 spaces. In most cases Sphinx should properly display the
documentation even if you forget to use 3 spaces, but try to check that you use
3 spaces for indentation within documentation.

## Module Documentation <a name="mod"></a>

Module documentation describes a single `.py` file. If a module cannot be
summarized in a single sentence, then you may want to consider splitting the
file into more logically-cohesive pieces. Modules are documented in the
following format:

    """
    :mod:`module_name` --- very brief module description
    ====================================================

    Description of the module.
    """

## Class Documentation <a name="class"></a>

Classes use a similar docstring style to modules, but also add special
documentation to describe member variables. It is likely that your class will
have _instance variables_, which are associated with a single instance of the
class. The `ivar` directive describes an instance variable, and is written in
the following format:

    :ivar <varname>: description of the member
    :type <varname>: type of the member

If you write a basic type such as `int`, Sphinx will automatically detect this
and link the documentation to the Python documentation for integer types. If you
use a different type, then you must write it in the form ``:class:`<classname>`
``.

Some classes will also have _class variables_, which are associated with the
class itself (similarly to static variables in languages such as Java). Class
variables are described using the `cvar` directive, and is written in exactly
the same format as above (but with `cvar` in place of `ivar`).

## Function Documentation <a name="func"></a>

Documentation for functions follow a similar style as for classes but document
parameters and return values instead of instance or class variables. You should
document all function parameters except for `self` and `class`. Parameters are
documented using the following format:

    :param <name>: description of the parameter
    :type <name>: type of the parameter

Return values describe what the function returns, and thus documentation is only
necessary if the function indeed returns something. Document a return value
using the following format:

    :returns: description of what the function returns
    :rtype: type of the returned value

Function descriptions are written as commands, not descriptions. This means that
when documenting a function, rather than describing the function by saying
something like "Calculates the minimum value of the array," you should instead
write "**Calculate** the minimum value..."

# More Information

If any part of this guide is unclear, please contact me and let me know. I'll be
happy to fix it.

Here are some additional resources on Sphinx, ReST, and documentation in general:

* [Documenting Your Project Using
  Sphinx](https://pythonhosted.org/an_example_pypi_project/sphinx.html)
* [Quick
  reStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickref.html)

# TODOs

Examples from SCION documentation