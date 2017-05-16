Breaking Changes
 - complex_*real_part, complex_*imaginary_part are replaced by methods complex_base_real_part and complex_base_imaginary_part. #1263

Bug Fixes
 - New functions vecbasic_set, vecbasic_erase in CWrappers - #1264
 - Add oo and zoo to the parser - #1261
 - Fix segmentation fault in LLVMDoubleVisitor - #1260
 - NaN and infs in JuliaStrPrinter - #1258