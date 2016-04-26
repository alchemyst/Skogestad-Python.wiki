At some point we want to package the functions we have developed here as a package on PyPI. This document details the steps that we should follow to do that.

The following steps need to be completed:
<ol>
    <li> Minimal package structure required.</li>
    <li>Correct arguments for `setup()`.</li>
    <li>Choose a versioning scheme.</li>
    <li>Testing</li>
    <li>Improve documentation.</li>
    <li>Reduce project dependencies**.</li>
    <li>Clean repository**.</li>
    <li>Licensing**</li>
    <li>Packaging the project.**</li>
</ol>

** Description to be added.



#### 1. Package Structure
The package must conform to the required PyPI structure before it can be published. This section discusses the files and structure needed to comply with the minimum requirements.

####1.1	Initial files
#####1.1.1	setup.py
Perhaps the most important file in the distribution, the `setup.py` file is used to install the distribution onto the user’s computer. This file is also used for the configuration of various aspects of the distribution.

#####1.1.2	setup.cfg
This is and ini file that contains the default options that are used in the `setup.py` commands.

#####1.1.3	README.rst
This is the readme file for the project, although not strictly required it gives information on the projects and goals of the project. The most common file format is reStructuredText using the `.rst` extension. This file is also automatically rendered by pages like GitHub.

##### 1.1.4 MANIFEST.in
This file is only needed in cases where `python setup.py sdist (or bdist_wheel)` don't automatically include certain files.
For details on writing a `MANIFEST.in` file see this [MANIFEST.in](https://docs.python.org/2/distutils/sourcedist.html#the-manifest-in-template) template.

##### 1.1.5 Package folder
Common practise dictates that all the python modules and packages be included in a single top-level package with the same name as the project.

The minimal structure of the initial files must look like the following:
```
skogestad/
    skogestad/
        __init__.py
    setup.py
    setup.cfg
    README.rst
    MANIFEST.in
```

#### 2. `setup()` args
The `setup.py` file contains a global `setup()` function. The arguments of this function define specific details of the project.
The `setup` function is imported from `setuptools`. The arguments to `setup` are the following:
* __name__: This is the name that will be used to import the project. The name in this case is `skogestad`.
* __version__: Gives the current version of the project.
* __description__: Short description of the project.
* __url__: Homepage for the project. In this case the [GitHub](https://github.com/alchemyst/Skogestad-Python) repository.
* __author__: Gives the author name.
* __author_email__: Contact detail.
* __license__: Provides details about the project license.
* __packages__: All the directories contained within the project. 'setuptools.find_packages' can be used to automatically find all packages. Manual specification nust conform to
[PEP 508](https://www.python.org/dev/peps/pep-0508/).
* __install_requires__: This key word specifies the package dependencies, e.g `numpy`.

The arguments listed above are the most important for this project, for a full list please see the `setuptools` [documentation](https://setuptools.readthedocs.org/en/latest/setuptools.html).
The `setup.py` file will have the following format:
```
from setuptools import setup, find_packages

setup(
    name='skogestad',
    version='',
    description='source code for skogestad book',
    url='https://github.com/alchemyst/Skogestad-Python',
    author='',
    author_email='',
    license='',
    packages=find_packages(),
    install_requires = []
)
```
The format above is not final and is only for illustration purposes.

#### 3. Versioning Scheme
Several different versioning schemes exist and use of these versioning schemes depend greatly on the needs of the project.
All versioning schemes must comply with [PEP 440](https://www.python.org/dev/peps/pep-0440/).
The following schemes are most common:
* __Semantic__: Recommended for new projects. Three part MAJOR.MINOR.MAINTENANCE scheme. This scheme makes it easy to use "compatible release" specifiers.
Python projects using this scheme must conform to clauses 1-8 of the [semantic versioning](http://semver.org/) specifications.
* __Date based__: Recommended for projects with regular time based release cadence. Generally takes the format YEAR.MONTH.
* __Serial__: Simplest form, consists a single number that is incremented with each release.

[Other](https://python-packaging-user-guide.readthedocs.org/en/latest/distributing/#choosing-a-versioning-scheme), more complex, schemes do exist but the above mentioned scheme are most likely sufficient for the needs of this project.
The choice of versioning scheme must be discussed with the author before implementation.
#### 4. Testing
Tests are required to ensure the package performs the way it should. The testing of the package must be included in the `setup()
` arguments in `setup.py`. The tests will also have their own subdirectory to prevent unnecessary clutter in the main directory.

The directory structure will now include a tests folder as displayed below:
```
skogestad/
    skogestad/
        __init__.py
    tests/
        __init__.py
    setup.py
    setup.cfg
    README.rst
    MANIFEST.in
```
A test package is needed to run the tests on the package. The best way to run the tests, if unsure about what to use,
is [Nose](https://nose.readthedocs.org/en/latest/). The testing must be incorporated into `setup()` as follows:
```
setup(
    ...
    test_suite='nose.collector',
    tests_require=['nose'],
    ...
)
```

To run the tests use the command `python setup.py test`.

#### 5. Documentation
The project's [documentation](https://skogestad-python.readthedocs.org/en/latest/) must be expanded and completed before the publication of the project on PyPI.
It is recommended that the documents be setup according to the [Numpy/Scipy](https://github.com/numpy/numpy/blob/master/doc/HOWTO_DOCUMENT.rst.txt) style guide.
It is also important for the function docstring to be complete and checked for spelling mistakes.

