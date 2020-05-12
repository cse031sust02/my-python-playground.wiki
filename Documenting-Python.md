# Intro

“Code is read more often than it is written”
— Guido van Rossum

When we write code, we write it for two primary audiences: our users and the developers (including us). Both audiences are equally important.

## Commenting vs Documenting

"Code Tells You How, Comments Tell You Why"
— [Jeff Atwood](https://blog.codinghorror.com/code-tells-you-how-comments-tell-you-why/)

In general, comments are designed for the developers, to help them in understanding the code, it's purpose and it's design.
- link to different types of comments in github based on [wiki](https://en.wikipedia.org/wiki/Comment_(computer_programming)#Uses)

Note that, We should write our codes in such way that we sohuld not need too many comments on our code. This is why Jeff Atwood mentioned ["The best kind of comments are the ones you don't need"](https://blog.codinghorror.com/when-good-comments-go-bad/)

Documenting code is describing its use and functionality to the users of the code. While it may be helpful in the development process, the main intended audience is the users. Documentations usually explains how to use something, not what a single statement does.

more details :
- https://www.youtube.com/watch?v=xuaTh5aor-Q
- https://realpython.com/documenting-python-code/#commenting-vs.-documenting-code

## Rules for comments in Python

Here are some rules according to PEP 8: 

- Comments should have a maximum length of 72 characters. If we need longer comment, we can break it into multiple lines

- Comments should be complete sentences. If a comment is a phrase or sentence, its first word should be capitalized, unless it is an identifier that begins with a lower case letter 

- Block Comments
    - Block comments generally apply to some (or all) code that follows them, and are indented to the same level as that code.
    ```python


    ```

- Inline Comments
    - An inline comment is a comment on the same line as a statement. Inline comments should be separated by at least two spaces from the statement. They should start with a # and a single space.
    ```pyton
    x = x + 1                 # Compensate for border
    ```

- Documentation Strings (docstrings)
    - Write docstrings for all public modules, functions, classes, and methods. Docstrings are not necessary for non-public methods, but you should have a comment that describes what the method does. This comment should appear after the def line.
    -  one liner docstrings : the closing """ should be on the same line
    ```
    """This is a function for something"""
    ```
    - multiline docstring : the closing """ should be on a line by itself
    ```
    """Return a foobang

    Optional plotz says to frobnicate the bizbaz first.
    """
    ```
    

## Documenting our projects with Sphinx
We can start with docstrings, add .rst files, then add Sphinx and Tox to make beautiful documentations. For example, check the documentation of [Requests Library](https://requests.readthedocs.io/en/master/) which is built in [such way](https://github.com/psf/requests/blob/master/docs/index.rst).


This [blog](https://opensource.com/article/19/11/document-python-sphinx) covered it very well.