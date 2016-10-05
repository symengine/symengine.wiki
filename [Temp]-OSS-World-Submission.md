# Introduction

SymEngine is a standalone fast symbolic manipulation library written in the C++ programming language. It is free and open source software, licensed under the MIT license. It currently developed and maintained by contributors, mostly students, from across the globe. The accessibility of the codebase and the open community model allow SymEngine to rapidly respond to the needs of users and developers.

SymEngine is used as a dependency by many libraries and tools to support research within a variety of domains, such as SageMath and other projects as described in the section below. Unlike many CAS’s, SymEngine does not invent its own programming language. C++ itself is used both for the internal implementation and end user interaction. The exclusive usage of a single programming language makes it easier for people already familiar with that language to use or develop SymEngine. Simultaneously, it enables developers to focus on mathematics, rather than language design. 

SymEngine is designed with a strong focus on usability as a library. Extensibility is important in its application program interface (API) design. Thus, SymEngine makes no attempt to extend the C++ language itself. The goal is for users of SymEngine to be able to include SymEngine alongside other C++ libraries in their workflow, whether that be in an interactive environment or as a programmatic part in a larger system.

The remainder of this document we present the key components of the SymEngine library and the design decisions taken. 

# Why SymEngine was born

SymPy was also built with a strong focus on the mathematical capabilities rather than language design using Python as its platform. But there were instances wherein Python turned out to be slow and there was need of something faster. Hence, SymEngine was conceptualized and developed keeping this in mind. It was planned to be the future fast optional core of SymPy and possibly of various other CAS.

### Goals

The overall broad goal is to be the fastest symbolic manipulation library (open source or commercial), we are already there for the subset of features implemented. This has to be maintained as more and more features are added. Another goal is to let SymEngine act as a core for various computer algebra systems. It can currently serve as a core for SymPy and Sage. A step taken towards this is the implementation of wrappers for various other languages like Python, Ruby, Julia, etc.

### Versus

Maple  : Proprietary and not free
GiNaC : Not as actively maintained, GPL licensed, relatively slow for the subset of features in SymEngine
Mathematica : Proprietary and not free
SymPy : Too slow 

### Why C++?

C++ was chosen as a platform for the combination of speed and safety. The library is very fast in release mode, but safe in debug mode. Having a decent compiler helps (not as good as Scala or Haskell, but much
better than Python) as it finds errors at compile time. There is just one language that is required for using and developing, thus easy to maintain, modify and use as opposed to several intertwined layers such as C + Cython + Python. It is also easier to create bindings to other languages like Python, Julia, Ruby and Haskell.

### Wrappers for other languages

Apart from the main C++ library, the SymEngine repository also contains thin wrappers to other languages like :

Python : https://github.com/symengine/symengine.py
Ruby : https://github.com/symengine/symengine.rb
Julia : https://github.com/symengine/symengine.jl

# Overview Of Capabilities

This section gives a basic introduction of SymEngine, and lists its features. A few features — polynomials, series, matrices, and number theory — are core components of SymEngine.

### Basics
Everything in SymEngine in a `Basic`, which is the most general symbolic expression. All other classes are specializations of this class. 

Symbolic variables, called symbols, must be defined and assigned to C++ variables before they
can be used. This is typically done through the symbol function. For instance,
```
RCP<const Basic> x = symbol(“x”);
RCP<const Basic> y = symbol(“y”);
```
creates two symbols representing variables named `x` and `y`. In this particular instance, these
symbols are all assigned to C++ variables of the same name. Expressions are created from symbols using SymEngine defined functions like `add`, `mul`, `sub`, `pow` etc. For instance, the
following C++ code creates the expression `(x + 3)/y`.
```
RCP<const Basic> res = div(add(x, integer(3)), y);
```
Note that the expression remains unevaluated: it is represented symbolically. Also note that `3` is converted into its symbolic form before being used in expressions. This is how symbolic expressions are created and manipulated. Of course, a lot more functionality and types of expressions exist.


### List of Features


### Multiple OS and compiler support
SymEngine strives to maintain compatibility with multiple operating systems and compilers. Currently, it runs on Linux (GCC, Clang, Intel), Windows (MSVC, MinGW, MinGW-w64) and OS X (GCC, Clang). All new patches are also checked and tested on these environments before merging.



# Architecture

Software architecture is of central importance in any large software project because it establishes predictable patterns of usage and development. This section describes the essential structural components of SymEngine, provides justifications for the design decisions that have been made, and gives example user-facing code as appropriate.

### Core

### Extensibility 

### Performance


## Benchmarks

This section illustrates few benchmarks for different CAS systems, compared with SymEngine.

#### Algebraic Expansion

```bash
Symbols x, y, z, w
Expression e = (w + x + y + z)**N
Expression f = e * (e + w)
Expand(f)
```
We measure the speed of expansion of `f` on different `N`. 

![enter image description here](http://i.imgur.com/nHmt4xw.png)

The graph is in log-log scale. As we can see, SymEngine, GiNaC, Mathematica and SymPy all have the same time complexity but SymEngine offers a constant speedup over all of them.

Maple operates faster than SymEngine and has a different time complexity. We suspect that this is because it shifts the symbolics to polynomials, which provides speedup because polynomial manipulations are much faster than symbolic manipulations. This was partially confirmed by testing Piranha (a specialized polynomial library) on the same benchmark.

#### Expansion & Substitution

```bash
Symbols a0, a1, a2, a3 ... aN
Expression e = (a0 + a1 + sin(a2) + sin(a3) .. sin(aN)) ** 2
Expand(e)
Substitute(e, a1 by -(sin(a2) + sin(a3) .. sin(aN)))
Expand(e)
```
We measure the time of execution versus the value of `N`

![enter image description here](http://i.imgur.com/xgOuc18.png)

SymEngine performs better than all the other systems. It matches the complexity of Maple and GiNaC while providing a constant speedup.


#### Series Expansion

```bash
SeriesExpand(sin(cos(x+1)) at x = 0, upto N degree)
```
We measure the time to expand the function at `x = 0` upto `N` degrees. The coefficients have high symbolic complexity, and act as a good measure for the CAS capabilities.

![enter image description here](http://i.imgur.com/r2en1Vb.png)

SymEngine outperforms all other engines on this benchmark.

# Developer Environment

### Encouraging contributors

In SymEngine we encourage collaborative work. Everyone is welcome to join and to implement a new feature, fix some bug, give general advice, etc. Also, we try to discuss everything and to review each other's work so that many eyes can see more thus raising the quality. General discussion takes place on symengine@googlegroups.com mailing list and in the issues. Some discussion also takes place on Gitter room. SymEngine has also participated in the Google Summer of Code since 2014, and has since had 9 students accepted to the program who have contributed to the majority of what SymEngine is now.

### Code Quality

The code throughout SymEngine is uniformly formatted and the styling guide is strictly followed. We use clang-format to enforce the styling rules. Developers can automatically format their code by running this script. Unformatted code is caught in the Continuous Integration.

### Well defined review process

We have a streamlined review process with new student developers particularly encouraged. A senior member of the team patiently reviews the work who directs 

### Continuous integration & testing

We have Continuous Integration setup on Travis CI and Appveyor which tests every patch for code quality and correctness on various platforms (i.e. Linux, Windows and Mac OS). Each patch is also tested against various possible build system setting. The patch lands into the master if it successfully passes the tests and lives up to the code quality requirements.  

We use the Catch as a testing framework for SymEngine wherein tests are added for the functionalities as and when they are developed. We also use Codecov to keep track of the coverage of tests across the library. 

### Liberal license

The MIT License is a permissive free software license and it puts only very limited restriction on reuse and has therefore an excellent license compatibility. Permission to use without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software.


## Projects that use SymEngine
	
There are several projects that depend on SymEngine as a library for implementing a part of their functionality.

### Python projects

 - pycftboot - A free frontend for the conformal bootstrap
 - supercft - Superconformal bootstrap in `2<d<4`
 - pyodesys - Straightforward numerical integration of symbolically defined ODE systems
 - pyneqsys - Solve symbolically defined systems of non-linear equations numerically.
 - chempy - Python package useful for (physical) chemistry
 - sym - Unified interface to symbolic manipulation libraries in Python
 - pyProximation - Solve systems of integro-differential equations
 - sympy - A computer algebra system written in pure Python

### Julia projects

 - dolang - Dolo modeling language
 - ParameterizedFunctions.jl - Functions with parameters for differential equations

## Conclusion and Future Work

SymEngine is a fast computer algebra system that provides a decent subset of features in traditional computer algebra. It can be used in a first-class way with other C++ projects. Unlike many other CAS’s, SymEngine is designed to be used in an extensible way: both as an end-user application and as a library. SymEngine uses C++ both as the internal language and the user language. This permits users to access to the same methods used by the library itself in order to extend it for their needs. Some of the planned future work for SymEngine includes work on improving the polynomial module, implementing the integration submodule, solvers submodule and assumptions system.

