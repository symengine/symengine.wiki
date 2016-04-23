Developed as part of [UC Davis Series Expansion project](https://github.com/symengine/symengine/wiki/UC-Davis-Series-Expansion-project) by Charles and Iris.

This compares the benchmarks between `UnivariateSeries`, `UPSeriesPiranha`, and `URatPSeriesFlint`. The benchmark was using the function `series` to build the series expansion from polynomial 
```
auto arg = add(x, pow(x, integer(2)));
auto ex = mul(sin(arg), cos(arg));
```

Performance of `UPSeriesPiranha` is currently 33802 ms and `URatPSeriesFlint` is 3962 ms. With the initial implementation, the performance of `UnivariateSeries` is 61686 ms, which is much too large. However, this is because there is a non-optimized implementation in original `series_generic`. As a first step to make this faster, we plan to have to move some of the series expansion implementation in SymPy which does have some optimizations in their series module.