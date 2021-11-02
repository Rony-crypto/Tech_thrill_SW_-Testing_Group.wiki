### Installation Process:
Follow the steps showed in the YouTube Video below (Link Given):
Link: [Installation](https://www.youtube.com/watch?v=WcUhGT4rs5o&ab_channel=AudreyTavares)

**Sphinx** is published on PyPI and can be installed from there:

pip install -U sphinx
We also publish beta releases:

pip install -U --pre sphinx
If you wish to install Sphinx for development purposes, refer to the contributors guide.


### Using Sphinx:
Sphinx is a tool that makes it easy to create intelligent and beautiful documentation for Python projects (or other documents consisting of multiple reStructuredText sources), written by Georg Brandl. It was originally created for the new Python documentation, and has excellent facilities for Python project documentation, but C/C++ is supported as well, and more languages are planned.

Sphinx uses reStructuredText as its markup language, and many of its strengths come from the power and straightforwardness of reStructuredText and its parsing and translating suite, the Docutils.

Among its features are the following:

* Output formats: HTML (including derivative formats such as HTML Help, Epub and Qt Help), plain text, manual pages and LaTeX or direct PDF output using rst2pdf
* Extensive cross-references: semantic markup and automatic links for functions, classes, glossary terms and similar pieces of information
* Hierarchical structure: easy definition of a document tree, with automatic links to siblings, parents and children
* Automatic indices: general index as well as a module index
* Code handling: automatic highlighting using the Pygments highlighter
* Flexible HTML output using the Jinja 2 templating engine
* Various extensions are available, e.g. for automatic testing of snippets and inclusion of appropriately formatted docstrings
* Setuptools integration

Source Code Documentation Example:
Source Code:
def foo(arg1, arg2):
    """
    A method's docstring with parameters and return value.
    
    Use all the cool Sphinx capabilities in this description, e.g. to give
    usage examples ...
    
    :Example:
 
    >>> another_class.foo('', AClass())        
        
    :param arg1: first argument
    :type arg1: string
    :param arg2: second argument
    :type arg2: :class:`module.AClass`
    :return: something
    :rtype: string
    :raises: TypeError
    """
        
        return '' + 1


**HTML Documentation:**

![](https://davidstutz.de/wordpress/wp-content/uploads/2016/12/sphinx.jpg)
