# SymEngine 0.4.1

This version is ABI compatible with v0.4.0

Bug Fixes
 - Fix LLVMDoubleVisitor save->load->save->load bug - #1549
 - Fix path prefix in Binder-based environments - #1554

New Functionality
 - Multi precision support for upper and lower gamma using MPFR 4 - #1544, #1545
 - Allow symengine rcp even in debug mode - #1548
 - Add loggamma function to C wrapper API - #1556
 - Add LLVM library path hint for CMake - #1553
 - LLVM 8 support - #1531

People who contributed to the release:
