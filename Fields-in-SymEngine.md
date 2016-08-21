Fields module implements the `GaloisField` concept in SymEngine.
The `GaloisField` class has been derived from `UIntPolyBase` as:
```
class GaloisField : public UIntPolyBase<GaloisFieldDict, GaloisField>
```
This allows us to use, `add_poly`, `mul_poly` and other Univariate Polynomial functions.

[About Univariate Polynomial](https://github.com/symengine/symengine/wiki/Univariate-Polynomials-in-SymEngine)

And the various operations of a finite field are implemented in `GaloisFieldDict` class.
The `GaloisFieldDict` is a dense reresentation, having a vector of `integer_class` with size equal to `polynomial's degree + 1` named `dict_` and an `integer_class` object for storing the characteristics of the field name `modulo_`.

Example a polynomial:
```C++
x**5 + 9x + 2
```
in `GF(5)` will have the representation as:
```C++
dict_ = [2, 4, 0, 0, 0, 1]
modulo_ = 5
```
so `dict_[i] is the coefficient of `i`th degree of variable in the polynomial.

All the operations ensure that there is no leading `zero` in the representation i.e. all the polynomials are stripped using `gf_istrip`. That means, we can't have:
`[2, 4, 0, 0, 0, 1, 0, 0] represent x**5 + 9x + 2`

This enables us to get the degree by 
```C++
unsigned degree() const
{
    if (dict_.empty())
        return 0;
    return dict_.size() - 1;
}
```

The arithmetic operators `+, -, *, /, %` are overloaded for the `GaloisFieldDict` class as:
```C++
template <typename T>
friend GaloisFieldDict operator+(const GaloisFieldDict &a, const T &b); //Currently  T can be `GaloisFieldDict` or `integer_class`.
// Similarly for '-', '*', '/', '%'

GaloisFieldDict operator-() const; // This negates the `dict_`

GaloisFieldDict &operator+=(const GaloisFieldDict &other);
GaloisFieldDict &operator+=(const integer_class &other);
// Similarly for '-', '*', '/', '%'

// And for powering, we have:
static GaloisFieldDict pow(const GaloisFieldDict &a, unsigned int p);
GaloisFieldDict gf_pow(const unsigned int n) const; // `a.gf_pow(n)` means a^n

GaloisFieldDict gf_gcd(const GaloisFieldDict &o) const; // `a.gf_gcd(o)` returns the gcd of `a` and `o`.
GaloisFieldDict gf_lcm(const GaloisFieldDict &o) const; // `a.gf_lcm(o)` returns the lcm of `a` and `o`.

void gf_div(const GaloisFieldDict &o, const Ptr<GaloisFieldDict> &quo,
                const Ptr<GaloisFieldDict> &rem) const; // a.gf_div(b) represents `a/b`

```

Documentation and source of the algorithms are given in the module.