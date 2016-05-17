Developed as part of [UC Davis Series Expansion project](https://github.com/symengine/symengine/wiki/UC-Davis-Series-Expansion-project) by Charles and Iris.

This compares the benchmarks between `UnivariateSeries`, `UPSeriesPiranha`, and `URatPSeriesFlint`. The benchmark was using the function `series` to build the series expansion from polynomial 
```
N = 1000;
auto arg = add(x, pow(x, integer(2)));
auto ex = mul(sin(arg), cos(arg));
auto res = SymEngine::UnivariateSeries::series(ex, "x", N);
```

With the same function `series`, performance of `UPSeriesPiranha` is currently 33802 ms and `URatPSeriesFlint` is 3962 ms. 

With the initial implementation, the performance of `UnivariateSeries` is 61686 ms, which is much too large.

As of May 16 ([#940](https://github.com/symengine/symengine/pull/940) merged) the `series` function for `UnivariateSeries` runs for 54555 ms.

##UnivariateExprPolynomial and UnivariatePolynomial Operation Performance
Thanks to a suggestion from Isuru, `UnivariateExprPolynomial` holds the dictionary, and `UnivariatePolynomial` holds a `UnivariateExprPolynomial`. This way all arithmetic operations are done in `UnivariateExprPolynomial` and some operations can be mutable. The benchmarks we used is: <br/>
```
RCP<const Symbol> x = symbol("x");
map_int_Expr p, q;
int N = 100000;
int N2 = 1000;
for (int i = 0; i < N; ++i) {
    Expression coef(pow(x, integer(i)));
    p[i] = coef;
}
for (int j = 0; j < N2; ++j) {
    Expression coef(pow(x, integer(j)));
    q[j] = coef;
}

UnivariateExprPolynomial ep(p), epq(q);
UnivariateExprPolynomial e({{0, Expression(7)}});
Expression coeff(7);
```

###Results
The change in `UnivariateExprPolynomial` and `UnivariatePolynomial` increased the performance of all the operations with the exception of multiplication. This because the multiplication between 2 polynomials containing more than 1 term, which is done with a naive implementation.

| Operation | Original times | Modified times |
| ------------- |-------------| -----|
| `ep + ep` | 193ms | 124ms |
| `ep += ep`| 192ms | 149ms |
| `ep - ep` |  260ms    | 231ms  |
| `ep -= ep`|    259ms   |  248ms   |
| `-ep` | 224ms | 106ms |
| `epq * epq` |   1418ms    |   2040ms  |
| `epq *= epq` | 1441ms | 2008ms|
| `ep * e`|    234ms   |  77ms  |
| `ep *= e`|   236ms    |  62ms   |
| `ep / coeff`|    298ms   |   146ms  |
| `ep /= coeff`|   298ms    |  126ms   |