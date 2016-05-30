As of May 30, 2016 this contains accurate documentation on the functionalities of the univariate and multivariate polynomials/series classes.

**Navigation** <br/>
[Univariate Polynomial]() <br/>
[Univariate Series]() <br/>
[Multivariate Polynomial]() <br/>
[Multivariate Series]() <br/>

## Univariate Polynomial
A UExprPoly object holds: 
* A variable (`symbol(std::string)`)
* A dictionary (`UExprDict(std::map)`)
* The degree (`int`)

`UExprDict` is wrapper class of a `std::map<int, Expression>` that is typedef as `map_int_Expr`, where the key value is of type `int` and the mapped value is of type `Expression`. `Expression` can hold any `Basic` mathematical structure. For a univariable polynomial `x**2 + 2*x + 1`, `UExprDict` would hold `{{0, 1}, {1, 2}, {1, 2}}`.

`UExprPoly` is inherited from the `UPolyBase` base class, which also contains the basic methods needed to perform operations for any kind of univariable polynomials. This is also similar to `UIntPoly`.

To use `UExprPoly` in a C++ project, include:
````
#include <symengine/polys/uexprpoly.h>
using SymEngine::UExprPoly;
using SymEngine::UExprDict;
using SymEngine::Symbol;
using SymEngine::symbol;
using SymEngine::Expression;
using SymEngine::map_int_Expr;
````
Individual functionalities can be chosen separately, or can be used with just `using namespace SymEngine;`

#### Functions
##### int compare( const Basic &o ) const;

Compare two polynomials. 

Parameter:
* `o`
    * A `Basic` object, which represent any mathematical expression that can be created in SymEngine

Return:
* 0 if both polynomials are equal.
* -1 if either 
    * Left polynomial has a lower degree than the right polynomial 
    * The string value of left polynomial’s variable is lower than the right polynomial’s variable
    * The left polynomial’s dictionary is smaller than the right polynomial’s dictionary
    * The left polynomial’s nth-term is smaller than the right polynomial’s nth-term
* Otherwise 1

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> P = uexpr_poly(x, {{0, 1}, {1, 2}});
    RCP<const UExprPoly> Q = uexpr_poly(x, {{0, 1}, {1, 2}, {2, 1}});
    RCP<const UExprPoly> R = uexpr_poly(y, {{0, 1}, {1, 2}, {3, 3}});
    std::cout << P->compare(*Q) << std::endl;
    std::cout << Q->compare(*Q) << std::endl;
    std::cout << R->compare(*Q) << std::endl;
````
Output:
````
    -1
    0
    1
````

##### Expression max_coef( ) const;

Return the coefficient value of the highest degree of the `UExprPoly`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> a = uexpr_poly(x, {{0, 1}, {1, 2}, {2, 4}});
    std::cout << a->max_coef() << std::endl;
````
Output:
````
    4
````

##### Expression eval( const Expression &x ) const;

Evaluates the `UExprPoly` at value `x`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> a = uexpr_poly(x, {{0, 1}, {1, 2}, {2, symbol("a")}});
    std::cout << a->eval(2) << std::endl;
````
Output:
````
    5 + 4*a
````

##### bool is_zero( ) const;

Return true if the polynomial equals 0.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> z = uexpr_poly(x, {{0, Expression(0)}});
    RCP<const UExprPoly> o = uexpr_poly(x, {{0, Expression(1)}});
    std::cout << z->is_zero() << std::endl;
    std::cout << o->is_zero() << std::endl;
````
Output:
````
    1
    0
````

##### bool is_one( ) const;

Return true if the polynomial equals 1.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> z = uexpr_poly(x, {{0, Expression(0)}});
    RCP<const UExprPoly> o = uexpr_poly(x, {{0, Expression(1)}});
    std::cout << z->is_one() << std::endl;
    std::cout << o->is_one() << std::endl;
````
Output:
````
    0
    1
````

##### bool is_minus_one( ) const;

Return true if the polynomial equals -1.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> mo = uexpr_poly(x, {{0, Expression(-1)}});
    RCP<const UExprPoly> o = uexpr_poly(x, {{0, Expression(1)}});
    std::cout << mo->is_minus_one() << std::endl;
    std::cout << o->is_minus_one() << std::endl;
````
Output:
````
    1
    0
````

##### bool is_integer( ) const;

Return true if the polynomial is an integer monomial.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> p = uexpr_poly(x, {{0, Expression(1)}, {1, Expression(2)}});
    RCP<const UExprPoly> i = uexpr_poly(x, {{0, Expression(6)}});
    std::cout << p->is_integer() << std::endl;
    std::cout << i->is_integer() << std::endl;
````
Output:
````
    0
    1
````

##### bool is_symbol( ) const;

Return true if the polynomial is a monomial with a coefficient of 1 and a degree of 1.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> i = uexpr_poly(x, {{0, Expression(6)}});
    RCP<const UExprPoly> s = uexpr_poly(x, {{1, Expression(1)}});
    std::cout << i->is_symbol() << std::endl;
    std::cout << s->is_symbol() << std::endl;
````
Output:
````
    0
    1
````

##### bool is_mul( ) const;

Return true if the polynomial is a monomial with a coefficient that is not 0 or 1 and a degree of 1 or greater.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> i = uexpr_poly(x, {{0, Expression(9)}});
    RCP<const UExprPoly> m = uexpr_poly(x, {{3, Expression(5)}});
    std::cout << i->is_mul() << std::endl;
    std::cout << m->is_mul() << std::endl;
````
Output:
````
    0
    1
````

##### bool is_pow( ) const;

Return true if the polynomial is a monomial with a coefficient of 1 and a degree greater than 1.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> m = uexpr_poly(x, {{3, Expression(5)}});
    RCP<const UExprPoly> po = uexpr_poly(x, {{5, Expression(1)}});
    std::cout << m->is_pow() << std::endl;
    std::cout << po->is_pow() << std::endl;
````
Output:
````
    0
    1
````

##### RCP\<const Basic\> diff( const RCP\<const Symbol\> &x ) const

Compute the derivative with respect to variable `x`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> a = uexpr_poly(x, {{0, 1}, {1, 2}, {2, symbol("a")}});
    std::cout << a->diff(x)->__str__() << std::endl;
````
Output:
````
    2*a*x + 2
````

##### RCP\<const Basic\> expand( const RCP\<const Basic\> &self );

Expand `self`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> a = uexpr_poly(x, {{1, 1}, {2, 1}, {3, symbol("a")}});
    RCP<const Basic> b = make_rcp<const Pow>(a, integer(3));
    std::cout << expand(b)->__str__() << std::endl;
````
Output:
````
    a**3*x**9 + 3*a**2*x**8 + (2*a + a*(1 + 2*a) + a**2)*x**7 + (1 + 6*a)*x**6 + (3 + 3*a)*x**5 + 3*x**4 + x**3
````

##### template \<typename Poly\> RCP\<const Poly\> add_upoly( const Poly &a, const Poly &b );

Return the sum of `a` and `b` when `a` and `b` have the same variable, otherwise throw a runtime exception.

Example:
````
    RCP<const Symbol> x = symbol("x");
    UExprDict adict_({{0, 1}, {1, 2}, {2, symbol("a")}});
    UExprDict bdict_({{0, 2}, {1, 3}, {2, symbol("b")}});
    const UExprPoly a(x, std::move(adict_));
    const UExprPoly b(x, std::move(bdict_));
    std::cout << add_upoly(a, b)->__str__() << std::endl;
````
Output:
````
    (a + b)*x**2 + 5*x + 3
````

##### template \<typename Poly\> RCP\<const Poly\> neg_upoly( const Poly &a );

Return the negation of `a`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    UExprDict adict_({{0, 1}, {1, symbol("a")}, {2, symbol("c")}});
    const UExprPoly a(x, std::move(adict_));
    std::cout << neg_upoly(a)->__str__() << std::endl;
````
Output:
````
    -c*x**2 - a*x - 1
````

##### template \<typename Poly\> RCP\<const Poly\> sub_upoly( const Poly &a, const Poly &b );

Return the difference of `a` and `b` when `a` and `b` have the same variable, otherwise throw a runtime exception.

Example:
````
    RCP<const Symbol> x = symbol("x");
    UExprDict adict_({{0, 1}, {1, 2}, {2, 1}});
    UExprDict bdict_({{0, 2}, {1, symbol("b")}, {2, symbol("a")}});
    const UExprPoly a(x, std::move(adict_));
    const UExprPoly b(x, std::move(bdict_));
    std::cout << sub_upoly(b, a)->__str__() << std::endl;
````
Output:
````
    (-1 + a)*x**2 + (-2 + b)*x + 1
````

##### template \<typename Poly\> RCP\<const Poly\> mul_upoly( const Poly &a, const Poly &b );

Return the product of `a` and `b` when `a` and `b` have the same variable and neither `a` or `b` are monomial constants.

Example:
````
    RCP<const Symbol> x = symbol("x");
    RCP<const UExprPoly> a = uexpr_poly(x, {{0, 1}, {1, symbol("b")}, {2, symbol("a")}});
    RCP<const UExprPoly> b = uexpr_poly(x, {{0, -1}, {1, -2}, {2, mul(integer(-1), symbol("a"))}});
    std::cout << mul_upoly(*a, *b)->__str__() << std::endl;
````
Output:
````
    -a**2*x**4 + (-2*a - a*b)*x**3 + (-2*a - 2*b)*x**2 + (-2 - b)*x - 1
````

##### RCP\<const UExprPoly\> uexpr_poly( RCP\<const Symbol\> i, UExprDict &&dict );

Construct a `UExprPoly` object with variable `i` and a dictionary `dict` in the form of a `UExprDict`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    UExprDict dict({{0, 1}, {1, 2}, {2, 1}});
    RCP<const UExprPoly> P = uexpr_poly(x, std::move(dict));
    std::cout << P->__str__() << std::endl;
````
Output:
````
    x**2 + 2*x + 1
````

##### RCP\<const UExprPoly\> uexpr_poly( RCP\<const Symbol\> i, map_int_Expr &&dict )

Construct a `UExprPoly` object with variable `i` and a dictionary `dict` in the form of a `map_int_Expr`.

Example:
````
    RCP<const Symbol> x = symbol("x");
    map_int_Expr dict = {{0, symbol("d")}, {1, 2}, {2, 3}, {3, symbol("a")}};
    RCP<const UExprPoly> P = uexpr_poly(x, std::move(dict));
    std::cout << P->__str__() << std::endl;
````
Output:
````
    a*x**3 + 3*x**2 + 2*x + d
````

## Univariate Series

#### Functions

## Multivarite Polynomial

## Multivariate Polynomial