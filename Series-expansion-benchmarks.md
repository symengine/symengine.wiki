Developed as part of [UC Davis Series Expansion project](https://github.com/symengine/symengine/wiki/UC-Davis-Series-Expansion-project) by Charles and Iris.

This compares the benchmarks between `UnivariateSeries`, `UPSeriesPiranha`, and `URatPSeriesFlint`. The benchmark was using the function `series` to build the series expansion from polynomial 
```
auto arg = add(x, pow(x, integer(2)));
auto ex = mul(sin(arg), cos(arg));
```

Performance of `UPSeriesPiranha` is currently 33802 ms and `URatPSeriesFlint` is 3962 ms. With the initial implementation, the performance of `UnivariateSeries` is 61686 ms, which is much too large.

##UnivariateExprPolynomial and UnivariatePolynomial
Thanks to a suggestion from Isuru, `UnivariateExprPolynomial` holds the dictionary, and `UnivariatePolynomial` holds a `UnivariateExprPolynomial`. This way all arithmetic operations are done in `UnivariateExprPolynomial` and some operations can be mutable. The benchmarks we used is: <br/>
```
// Original UnivariateExprPolynomial


// Modified UnivariateExprPolynomial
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
map_int_Expr e({{0, Expression(7)}});
Expression coeff(7);
```

| Operation | Original times | Modified times |
| ------------- |-------------| -----|
| `ep + ep` | 193ms | 180ms |
| `ep += ep`| 192ms | 86ms |
| `ep - ep` |  260ms    | 276ms  |
| `ep -= ep`|    259ms   |  186ms   |
| `-ep` | 224ms | 181ms |
| `epq * epq` |   1418ms    |   1979ms  |
| `epq *= epq` | 1441ms | 1943ms|
| `ep * e`|    234ms   |  227ms  |
| `ep *= e`|   236ms    |  57ms   |
| `ep / coeff`|    298ms   |   239ms  |
| `ep /= coeff`|   298ms    |  271ms   |