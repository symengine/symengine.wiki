Breaking Changes
 - `complex_*real_part`, `complex_*imaginary_part` are replaced by methods `complex_base_real_part` and `complex_base_imaginary_part`. #1263

Bug Fixes
 - Add `oo` and `zoo` to the parser - #1261
 - Fix segmentation fault in `LLVMDoubleVisitor` - #1260
 - `NaN` and `inf`s in `JuliaStrPrinter` - #1258

New Functionality
 - New functions `vecbasic_set`, `vecbasic_erase` in CWrappers - #1264