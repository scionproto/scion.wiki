This page is still under construction.

This page teaches you how to build the Python documentation.

# Basic Build Process

Change into the `sphinx-doc/` directory and run the command

    make html

This will generate the documentation and place the files in `sphinx-doc/_build`. You can then open the HTML files in your browser and view the documentation.

# Common Build Errors

## failed to import module `module`; the following exception was raised

If you see this, fix the exceptions and try again. If you see a "bad magic number" error, clear the `.pyc` files in the relevant directory.

## toctree contains reference to document `doc.rst` that doesn't have a title; no link will be generated

This usually occurs after a failure to import a module. Since we use Autodoc within Sphinx, any failure to import will prevent the documentation from being generated.