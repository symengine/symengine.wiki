Breaking Changes
 - `complex_*real_part`, `complex_*imaginary_part` are replaced by methods `complex_base_real_part` and `complex_base_imaginary_part`. #1263

Bug Fixes
 - Add `oo` and `zoo` to the parser - #1261
 - Fix segmentation fault in `LLVMDoubleVisitor` - #1260
 - `NaN` and `inf`s in `JuliaStrPrinter` - #1258

New Functionality
 - Functions `column_exchange_dense`, `row_join`, `col_join`, `row_del` and `col_del` in class `DenseMatrix` - #1269
 - New functions `vecbasic_set`, `vecbasic_erase`, `setbasic_erase` in CWrappers - #1264, #1272