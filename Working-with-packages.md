When your code is more mature it may be convenient to create a package. This can be done with the [pyscaffold package](https://pyscaffold.org).

    putup myproject -p mypackage -l gpl3

_myproject_ will be the name of the folder in which the package template is created, while _mypackage_ will be the name of the package that will be generated in the _src_ folder

You can start developing your package by starting a new repository, or by opening a branch in your current repository. You can install the package in your python installation by the following commands:

    git clone https://github.com/TUDelft-CITG/myproject
    cd myproject
    pip install -U pip
    pip install -U setuptools
    pip install -e .