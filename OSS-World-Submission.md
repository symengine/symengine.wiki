# Introduction

[SymEngine](https://github.com/symengine/symengine) is a standalone fast symbolic manipulation library written in the C++ programming language. It allows computation over mathematical expressions in a way which is similar to the traditional manual computations of mathematicians and scientists. It is free and open source software, licensed under the MIT license. It is currently developed and maintained by contributors, mostly students, from across the globe. The accessibility of the codebase and the open community model allow SymEngine to rapidly respond to the needs of users and developers.

SymEngine is used as a dependency by many libraries and tools to support research within a variety of domains, such as SageMath and other projects as described in the section below. Unlike many Computer Algebra Systems (CAS), SymEngine does not invent its own programming language. C++ itself is used both for the internal implementation and end user interaction. The exclusive usage of a single programming language makes it easier for people already familiar with that language to use or develop SymEngine. Simultaneously, it enables developers to focus on mathematics, rather than language design. 

SymEngine is designed with a strong focus on usability as a library. Extensibility is important in its application program interface (API) design. Thus, SymEngine makes no attempt to extend the C++ language itself. The goal is for users of SymEngine to be able to include SymEngine alongside other C++ libraries in their workflow, whether that be in an interactive environment or as a programmatic part in a larger system.

The remainder of this document we present the key components of the SymEngine library and the design decisions taken. We provide emphasis on the feature set and architecture of SymEngine and also present the benchmarking results.

# Why SymEngine was born

[SymPy](https://github.com/sympy/sympy) is full featured CAS written in Python which was started in 2005. It was also built with a strong focus on the mathematical capabilities rather than language design using Python as its platform. But there were instances wherein Python turned out to be slow and there was need for something faster. Hence, SymEngine was conceptualized and developed keeping this in mind. It was planned to be the future fast optional core of SymPy and possibly of various other CAS.

### Goals

The overall broad goal is to be the fastest symbolic manipulation library (open source or commercial), we have already achieved this for the subset of features implemented. This has to be maintained as more and more features are gradually added. Another goal is to let SymEngine act as a core for various computer algebra systems. It can currently serve as a core for SymPy and Sage. Another vision of SymEngine, is to be able to use it in any environment and from any language of your choice. To aid this, SymEngine currently implements wrappers for various other languages like Python, Ruby, Julia, etc. and is supported on Linux, Windows & OSX.

### Why C++?

C++ was chosen as a platform for the combination of speed and safety. 

Being a compiled language, the compiler helps as it finds errors at compile time itself. Also, there is just one language that is required for using and developing, thus easy to maintain, modify and use as opposed to several intertwined layers such as C + Cython + Python. It is also easier to create bindings to other languages like Python, Julia, Ruby and Haskell. C++ also allows reasonably high level abstractions which leads to simple and maintainable code.

The library is very fast in release mode as we now closer to bare metal assembly. C++ allows direct memory handling for access, allocation and deallocation. This also provides us the freedom to tweak how and when things are done.

At the same time, C++ can be made safe in debug mode. In debug mode, SymEngine does not use raw C++ pointers and does not handle memory allocation or deallocation directly. Instead, it uses the `Teuchos::RCP` as it is a reference counted implementation of C++ pointers. `Teuchos` automatically checks for dangling and null pointers and warns the user accordingly. When compiled in Release mode, the reference counted pointers are seamlessly replaced and execute as fast as raw C++ pointers. 


### Comparison

SymEngine offers advantages over its commercial and open source competitors. Some of those are listed below.

- [Maple](https://www.maplesoft.com/)  : Proprietary and not free
- [GiNaC](http://www.ginac.de/) : Not as actively maintained, GPL licensed, relatively slower than SymEngine for a subset of features
- [Mathematica](https://www.wolfram.com/mathematica/) : Proprietary and not free
- [SymPy](https://www.github.com/sympy/sympy) : Too slow and cannot handle larger expressions



### Wrappers for other languages

Apart from the main C++ library, the SymEngine repository also contains thin wrappers to other languages like :

Python : https://github.com/symengine/symengine.py
Ruby : https://github.com/symengine/symengine.rb
Julia : https://github.com/symengine/symengine.jl

# Overview Of Capabilities

Although most of SymEngine’s feature set cannot be covered in depth in this document, we cover the basic functionality of a small subset of them. A few features — symbols, polynomials, series, matrices, and numbers — are core components of SymEngine.

### Basics
All symbolic classes in SymEngine are derived from `Basic`, the base symbolic class, which is the most general symbolic expression.

Symbolic variables, called symbols, must be defined and assigned to C++ variables before they can be used. This is typically done through the symbol function. For instance,

```cpp
RCP<const Basic> x = symbol(“x”);
RCP<const Basic> y = symbol(“y”);
```

Creates two symbols representing variables named `x` and `y`. In this particular instance, these symbols are assigned to C++ variables of the same name. Expressions are created from symbols using SymEngine defined functions like `add`, `mul`, `sub`, `pow` etc. For instance, the following C++ code creates the expressions `(x + 3)/y` and `x**(y - 2)` respectively.


```cpp
RCP<const Basic> a = div(add(x, integer(3)), y);
RCP<const Basic> b = pow(x, sub(y, integer(2)));
```
Note that the expression remains unevaluated: it is represented symbolically. Also note that the machine integers are converted into their symbolic form before being used in expressions. This is how symbolic expressions are created and  manipulated. Of course, a lot more functionality and types of expressions exist.

### Numbers

SymEngine provides features to handle numbers, real or complex, symbolically. All the number classes in SymEngine are derived from the base class `Number`. `Integer`, `Rational` and `Complex` classes are derived and used to represent symbolic integer, rational and complex numbers respectively. They use multiprecision integers and rationals internally. These are provided via external number libraries. By default, SymEngine uses the GMP library, however numbers from other libraries like Flint and Piranha can be used. The choice of the type of multiprecision numbers is provided at compile time.
```cpp
RCP<const Basic> i2, r4_3, sum, c;

i2 = integer(2);
// i2 is now a symbolic integer with value 2
r4_3 = rational(8, 6);	
// r4_3 = automatically canonicalized to 4/3
sum = add(i7, r4_3) 
// sum = rational(25, 3)
c = Complex::from_two_nums(*r4_3, *r4_3);
// c = 4/3 + i*4/3
```

SymEngine also supports real numbers apart from rationals. They can be represented using machine `double` as in `RealDouble` and `ComplexDouble`, or using arbitrary precision numbers from external libraries as in `RealMPFR` and`ComplexMPC`(from MPFR and MPC respectively). 
```cpp
RCP<const Basic> r1, r2, r3;

r1 = pow(x, real_double(0.0));
r2 = real_double(1.0);
// r1 == r2 == 1.0

r3 = complex_double(std::complex<double>(0.1, 0.2));
// r3 = 0.1 + i * 0.2
```
SymEngine also has a broad submodule of number theory functions implemented, which operates on integers. One such example is shown below.
```cpp
RCP<const Integer> i21 = integer(21);
unsigned int n = factor_lehman_method(outArg(f), *i21);
// Lehman's method returns only a proper divisor when composite
// n == 2
```



### Functions / Derivatives

SymEngine has a good set of mathematical functions implemented including trigonometric, hyperbolic, gamma related functions, etc. These functions and their inverses can be handled symbolically with the ability to evaluate as and when needed. Differentiation of the functions, and in general of any SymEngine expression, has also been implemented.

```cpp
RCP<const Basic> r1, r2, r2d r3, r4, r4d;
RCP<const Basic> zero = integer(0);

r1 = sin(zero) 
// r1 == zero

r2 = sin(asin(x));
// r2 == x

r2d = r2->diff(x);
// r2d == integer(1)

r3 = max({x, y, x});
// r3 == max({x, y})

r4 = gamma(x);
// r4 = gamma(x)

r5 = r4->diff(x);
// r5 = mul(gamma(x), polygamma(zero, x));
```

In SymEngine you can also define your own functions as function symbols. A variety of operations can be done using these symbols.
```cpp
RCP<const Basic> fs, r, ts;
fs = function_symbol("f", pow(x, integer(2)));  // fs == f(2**x)
// RCP<const Basic> r = f->diff(x); // r = f(2**x) * 2**x
// RCP<const Basic> ts = Subs::create(fs, {{log(x)}}); 
// t( = f(2**x) * 2**x
....
```

### Parsing / Printing
SymEngine implements a full fledged printer which works in a modular fashion. The printer is extendable and any type of custom printing can be implemented with ease. SymEngine also implements a simple and fast parser, which converts strings to the corresponding SymEngine symbolic expressions.

```cpp
s = "2**(3+2)+ 10";
res = parse(s); 
// res == integer(42)

s = "3*y + (2*y)";
res = parse(s);
// res == mul(y, integer(5));

s = "sin(asin(x)) + y";
res = parse(s);
// res == add(x, y)

s = "max(x, y, max(x))";
res = parse(s);
// res == max(x, y)

s = "x + max((3, 2+1)";
throws_as(parse(s), ParseError);

s = "2..33 + 2";
throws_as(parse(s), ParseError);
```

### Matrices

SymEngine has dense as well as sparse matrices implemented. Basic algebra of matrices and a variety of decompositions including fraction free decompositions have been implemented.

```cpp
RCP<const Basic> one = integer(1), mone = integer(-1);
RCP<const Basic> two = integer(2), four = integer(4);

DenseMatrix A = DenseMatrix(3, 3, {one, two, mone, 
                                   one, zero, one, 
                                   two, mone, four});
DenseMatrix B = DenseMatrix(3, 3);
fraction_free_gaussian_elimination(A, B);
// B == [ 1  2 -1 ]
//      [ 0 -2  2 ]
//      [ 0  0 -2 ]
```

### Polynomials

SymEngine has support for both univariate polynomials and multivariate polynomials. There are specialized polynomials based on the type of coefficients (`Integer`, `Rational` or `Expression`), having specialized algorithms for manipulation depending on this type. Internally, SymEngine uses a sparse dictionary approach for storing polynomials.



```cpp
RCP<const UIntPoly> R, S;
RCP<const Basic> Rdx, Rdy;

R = UIntPoly::from_vec(x, {1_z, 0_z, 2_z, 1_z});
// R->__str__() == "x**3 + 2*x**2 + 1"

S = UIntPoly::from_dict(x, {{0, 2_z}});
// S->__str__() == "2"

Rdx = R->diff(x);
Rdy = R->diff(y);
// Rdx->__str__() == "3*x**2 + 4*x"
// Rdy->__str__() == "0"

// other types of SymEngine polys : URatPoly, UExprPoly, MIntPoly
// other functions are add_poly, sub_poly, mul_poly, pow_poly etc.
```


As SymEngine is not a specialized polynomial library, it offers interfaces to polynomials from specialized libraries such as Piranha and Flint for the user to use.  The polynomials from these libraries have been seamlessly wrapped into SymEngine and can be used directly by the user. The user just needs to specify which libraries to use at compile time.


```cpp
RCP<const UIntPolyFlint> c, d, cd;

c = UIntPolyFlint::from_dict(x, {{0, 6_z}, {1, 8_z}, {2, 2_z}});
// c->__str__() == “2*x**2 + 8*x + 6”
d = UIntPolyFlint::from_dict(x, {{1, 4_z}, {2, 4_z}});
// d->__str__() == “4*x**2 + 4*x”

cd = gcd_upoly(*c, *d);
// cd->__str__() == "2*x + 2"

// UIntPolyFlint is the SymEngine wrapper around Flint polynomials
// Similarly have URatPolyFlint, UIntPolyPiranha & URatPolyPiranha
```

SymEngine also implements methods to convert arbitrary symbolics to SymEngine and vice versa. This proves useful to speedup symbolic operations.

```cpp
RCP<const Basic> i2 = integer(2), i3 = integer(3);
RCP<const Basic> basic;
RCP<const UIntPoly> upoly;
RCP<const MIntPoly> mpoly;

// sin(x) + sin(x)**2 
basic = add(pow(sin(x), i2), sin(x));
upoly = from_basic<UIntPoly>(basic);
// upoly->gen == sin(x)
// upoly == UIntPoly::from_vec(sin(x), {0, 1, 1});

// x**x + x**(x/2) + x**(x/3)
basic = add(pow(x, x), add(pow(x, div(x, i2)), pow(x, div(x, i3))));
upoly = from_basic<UIntPoly>(basic);
// upoly->gen == x**(x/6)
// upoly == UIntPoly::from_vec(pow(x, div(x, i6)), {0, 0, 1, 1, 0, 0, 1})

// x + y + x*y
basic = add({x, y, mul(x, y)});
mpoly = from_basic<MIntPoly>(basic);
// mpoly->gens == “x**(x/6)”
// mpoly == MIntPoly::from_dict({x,y}, {{{0,1}, 1}, {{1,0}, 1}, {{1,1}, 1}})
```

It can be used in conjunction with parsing to create polynomials with the utmost ease.

```cpp
RCP<const UIntPoly> poly, t1, t2, t3;

// we can do
s = "2*(x+1)**10 + 3*(x+2)**5";
poly = from_basic<UIntPoly>(parse(s));

// instead of
t1 = pow_upoly(*UIntPoly::from_vec(x, {{1_z, 1_z}}), 10);
t2 = UIntPoly::from_vec(x, {{2_z}});
t1 = mul_upoly(*t1, *t2);
t2 = pow_upoly(*UIntPoly::from_vec(x, {{2_z, 1_z}}), 5);
t3 = UIntPoly::from_vec(x, {{3_z}});
t2 = mul_upoly(*poly4, *t2);
poly = add_upoly(*t1, *t2);
```

### Series
Currently, SymEngine only supports univariate series. Similar to polynomials, SymEngine uses the polynomials from Piranha and Flint to provide the user with specialized and faster series.
```cpp
RCP<const Basic> ex, ser;

ex = div(integer(1), add(integer(1), x));
// expansion of 1 / (x + 1)
ser = series(ex, x, 10); 
// ser == "1 - x + x**2 - x**3 + x**4 - x**5 + x**6 - x**7 + x**8 - x**9"
```

### Wrappers
Here is an example on how easy it is to use the Python wrappers, provided by SymEngine.
```python
>>> from symengine import var
>>> var("x y z")
(x, y, z)
>>> e = (x+y+z)**2
>>> e.expand()
2*x*y + 2*x*z + 2*y*z + x**2 + y**2 + z**2

```

### Multiple OS and compiler support
SymEngine strives to maintain compatibility with multiple operating systems and compilers. Currently, it runs on Linux (GCC, Clang, Intel), Windows (MSVC, MinGW, MinGW-w64) and OS X (GCC, Clang). All new patches are also checked and tested on these environments before merging.


# Architecture

Software architecture is of central importance in any large software project because it establishes predictable patterns of usage and development. This section describes the essential structural components of SymEngine, provides justifications for the design decisions that have been made, and gives example user-facing code as appropriate.

### Core

A computer algebra system stores mathematical expressions as data structures. For example, the mathematical expression `x + y` is represented as a tree with three nodes, `+`, `x`, and `y`, where `x` and `y` are ordered children of `+`. As users manipulate mathematical expressions with traditional mathematical syntax, the CAS manipulates the underlying data structures. Symbolic computations such as differentiation, simplification, etc. are all functions that consume and produce expression trees.

In SymEngine every symbolic expression is an instance of the class `Basic`, the superclass of all
SymEngine types providing common methods to all SymEngine tree-elements, such as traversals. 

While we have been declaring symbols and integers, these usually form the leaves of this tree. Expressions such as `2**x` are represented as `Pow(2, x)`, where Pow is the root of the tree. Expressions such as `2**x + x*y` have trees looking as follows

![enter image description here](http://i.imgur.com/CiFZwoG.png)

### Extensibility 

While the core of SymEngine is relatively small, it is very easily extensible. This is due, in part, to the fact that the same language, C++, is used both for the internal implementation and the external usage by users. All of
the extensibility capabilities available to users are also utilized by SymEngine itself. This eases the
transition pathway from SymEngine user to SymEngine developer.

The typical way to create a custom SymEngine object is to subclass an existing SymEngine class. As it was stated before, all SymEngine classes used for expression trees should be subclasses of the base class `Basic`. There are specializations of the `Basic` class implemented, like  `Function`, `Number`, etc. that are used to implement their respective features.

For example, consider the `Function` class which makes it easier to define mathematical functions called with arguments. This includes named functions like `sin` and `log` as well as undefined function symbols like `f(x)`. All the mathematical functions are specializations of this class `Function`. Thus, for a user to add a new functions, he has to subclass from `Function` or any other already implemented class.

### Performance

Being a standalone C++ library with minimal external dependencies, SymEngine is as performant as its commercial and open source competitors. The development version of SymPy has recently started to use SymEngine as an optional backend, initially in `sympy.physics.mechanics` only. Future work will involve allowing more algorithms in SymPy to use SymEngine as a backend. The exact details benchmarking is presented below

# Benchmarks

This section illustrates few benchmarks for different CAS systems, compared with SymEngine. 

### Algebraic Expansion

```bash
Symbols x, y, z, w
Expression e = (w + x + y + z)**N
Expression f = e * (e + w)
Expand(f)
```
We measure the speed of expansion of `f` on different `N`. 

![enter image description here](http://i.imgur.com/nHmt4xw.png)

The graph is in log-log scale. As we can see, SymEngine, GiNaC, Mathematica and SymPy all have the same time complexity but SymEngine offers a constant speedup over all of them.

Maple operates faster than SymEngine and has a different time complexity. We suspect that this is because it shifts the symbolics to polynomials, which provides a speedup because polynomial manipulations are much faster than symbolic manipulations. This was partially confirmed by testing Piranha (a specialized polynomial library) on the same benchmark.

### Expansion & Substitution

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


### Series Expansion

```bash
SeriesExpand(sin(cos(x+1)) at x = 0, upto N degree)
```
We measure the time to expand the function at `x = 0` upto `N` degrees.
The coefficients have high symbolic complexity, and act as a good measure for the CAS capabilities.

![enter image description here](http://i.imgur.com/r2en1Vb.png)

SymEngine outperforms all other engines on this benchmark.

#Developer Environment

### Encouraging contributors

In SymEngine we encourage collaborative work. Everyone is welcome to join and to implement a new feature, fix some bug, give general advice, etc. Also, we try to discuss everything and to review each other's work so that many eyes can see more thus raising the quality. General discussion takes place on [symengine@googlegroups.com](https://groups.google.com/forum/#!forum/symengine) mailing list and in the issues. Some discussion also takes place in [Gitter](gitter.im/symengine/symengine) room. SymEngine has also participated in the [Google Summer of Code](https://summerofcode.withgoogle.com/) since 2014, and has since had 9 students accepted to the program who have contributed to the majority of what SymEngine is now.

### Code Quality

The code throughout SymEngine is uniformly formatted and the styling guide is strictly followed. We use [clang-format](http://clang.llvm.org/docs/ClangFormat.html) to enforce the styling rules. Developers can automatically format their code by running this script. Unformatted code is caught in the Continuous Integration.

### Well defined review process

We have a streamlined review process with new student developers particularly encouraged. A senior member of the team patiently reviews the work and directs to the solution. Once the Pull Request is approved by a team member and the tests pass, it is merged into the main repository.who

### Continuous integration & testing

We have Continuous Integration setup on Travis CI and Appveyor which tests every patch for code quality and correctness on various platforms (i.e. Linux, Windows and OS X). Each patch is also tested against various possible build system setting. The patch lands into the master if it successfully passes the tests and lives up to the code quality requirements.  

Contributors are guided to add tests for the functionality and features they have implemented, as a check to confirm what thev'ye done is sound. SymEngine uses the [Catch](https://github.com/philsquared/Catch) testing framework for making this testing possible, wherein tests are added for the functionalities as and when they are developed.

### Liberal license

The MIT License is a permissive free software license and it puts only very limited restriction on reuse and has therefore an excellent license compatibility. Permission to use without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software.

### Projects that use SymEngine
	
There are several projects that depend on SymEngine as a library for implementing a part of their functionality.

#### Python projects

 - pycftboot - A free frontend for the conformal bootstrap
 - supercft - Superconformal bootstrap in `2<d<4`
 - pyodesys - Straightforward numerical integration of symbolically defined ODE systems
 - pyneqsys - Solve symbolically defined systems of non-linear equations numerically.
 - chempy - Python package useful for (physical) chemistry
 - sym - Unified interface to symbolic manipulation libraries in Python
 - pyProximation - Solve systems of integro-differential equations
 - sympy - A computer algebra system written in pure Python

#### Julia projects

 - dolang - Dolo modeling language
 - ParameterizedFunctions.jl - Functions with parameters for differential equations

# Conclusion and Future Work

SymEngine is a fast computer algebra system that provides a decent subset of features in traditional computer algebra. It can be used in a first-class way with other C++ projects. Unlike many other CASs, SymEngine is designed to be used in an extensible way: both as an end-user application and as a library. SymEngine uses C++ both as the internal language and the user language. This permits users to access to the same methods used by the library itself in order to extend it for their needs. Some of the planned future work for SymEngine includes work on improving the polynomial module, implementing the integration submodule, solvers submodule and assumptions system.

>"The purpose of computation is insight, not numbers."
						- Richard Hamming
