## Intro :

According to [Wikipedia](https://en.wikipedia.org/wiki/Lint_(software)),
> lint, or a linter, is a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs

Pylint is a tool that checks for errors in Python code, tries to enforce a coding standard and looks for code smells. It can also look for certain type errors, it can recommend suggestions about how particular blocks can be refactored and can offer you details about the code's complexity.

Other similar projects would include [pychecker](http://pychecker.sourceforge.net/), [pyflakes](https://pypi.org/project/pyflakes/), [flake8](https://flake8.pycqa.org/en/latest/), and [mypy](https://github.com/python/mypy). The default coding style used by Pylint is close to PEP 008.

> src : [Pylint User Manual](https://pylint.readthedocs.io/en/latest/intro.html)

The Python community has formalized some recommended programming styles to help everyone write code in a common, agreed-upon style that makes the most sense for shared code. This style is captured in PEP-8. Pylint can be a quick and easy way of seeing if your code has captured the essence of PEP-8 and is therefore friendly to other potential users.

#### Formatting vs Linting : 
Linting is distinct from [Formatting](https://code.visualstudio.com/docs/python/editing#_formatting) because linting analyzes how the code runs and detects errors whereas formatting only restructures how code appears.

Formatting tools for python : [autopep8](https://pypi.org/project/autopep8/), [black](https://github.com/psf/black) and [yapf](https://github.com/google/yapf) etc 

## Install : 

```
$ pip install pylint
```

or , in Ubuntu
```
$sudo apt-get install pylint
```

## Running Pylint :

Pylint is meant to be called from the command line.
```
$ pylint [options] modules_or_packages
```

It is also possible to call Pylint from another python program. i.e:

```
import pylint.lint
pylint_opts = ['--version']
pylint.lint.Run(pylint_opts)
```

## Extra :

#### UML diagrams :
Pylint is shipped with [Pyreverse](https://pypi.org/project/pyreverse/) which creates UML diagrams for python code.

#### Continuous integration :
Running Pylint on our project's code can be automated using [Apycot](https://pypi.org/project/apycot/), [Hudson](https://www.eclipse.org/hudson/) or [Jenkins](https://www.jenkins.io/).

#### VSCode : 

Visual Studio Code is a very good IDE for [linting Python codes](https://code.visualstudio.com/docs/python/linting). By default, linting for Python is enabled using Pylint, and we can enable other linters of your choice.

Example : 
```
{
    "python.pythonPath": "/usr/bin/python3",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.linting.pep8Enabled": true
}
```
