# Welcome to the project_template wiki!

If you are here I assume you are looking into python project packaging and/or python project templates.  I have found tons of resources on line about `how to package python`.  It is very unclear at times who is right or wrong and why.  I do not pretend to be an all knowing authority.  However I have started to assemble what I've seen across my internet wondering about what I think are best practices for building an empty shell of a package. What I wanted to cover in this project was fairly simple:

1. A simple template that allowed for relatively quick creation of a python project.
1. It needs to provide out of the box support for what I think of as required aspects of a professional project that does not try to lock users in to a specific vendor or way of doing things.
  * **Unit tests**: I believe an professional or enterprise project requires unit testing.  I have looked at a number of unit testing options `unittest`, `nose2` and `pytest`. I have ended on `pytest` because it supports `unittest` and `nose2` tests, and from what I understand and see it operates better and allows for more configuration.
  * **Code coverage**: There is very little point in doing unit tests **if** the unit tests only cover a small fraction of your functionality. (in my kind of humble opinion) So the package `coverage` is used to make sure that the unit tests provide a level that gives confidence to consumers of that project. 
  * **Multi-Environment functionality**: Rarely do projects I create run in a single environment any more.  I work with multiple platforms and am required to support several versions of python within the same project.  `tox` is the only tool I have found that allows testing in those environments. 
  * **Documentation**: Documentation is done with `Sphinx` as it seems to be the de-facto standard for python project documentation. It is used by Python itself... good enough for me.
