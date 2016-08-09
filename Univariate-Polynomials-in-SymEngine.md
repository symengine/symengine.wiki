## The Base
The superclass of all univariate polynomials is the `UPolyBaseClass` which is a CRTP. An end polynomial class has just two things, a `Basic` which is the generator of the said polynomial and a container, which contains the data of the polynomial (basically the degree, what is the coefficient of each monomial etc.).

The container needs to have operators overloaded for it to function as an internal for a polynomial. So, for Piranha we use `piranha::polynomial` as the container and for Flint we use the custom wrappers around `fmpz_poly`/`fmpq_poly` etc. For SymEngine we created a new template class `ODictWrapper` which is a wrapper around `std::map`. This wrapper implements all the operator overloads required, and maintains the data in the standard sparse polynomial representation.

The advantage of maintaining a standard set of overloads for the containers is that now, functions can be written as 
```
template <typename Poly>
RCP<const Poly> mul_upoly(const Poly &a, const Poly &b)
{
    auto dict = a.get_poly();
    dict *= b.get_poly();
    return Poly::from_container(a.get_var(), std::move(dict));
}
```
and be used by any univariate polynomial class. Some general purpose functions are `add_upoly`, `sub_upoly`, `mul_upoly`, `neg_upoly` and `pow_upoly`.



