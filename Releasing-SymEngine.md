1. Update the AUTHORS page

2. Change the version in https://github.com/symengine/symengine/blob/v0.3.0/CMakeLists.txt#L6
   (If there's ABI breakage update minor version.)

3. Tag a rc1 release on github and add Release Notes.

4. Download the source archive from github and upload the archive as a release artifact.

5. Update symengine.py and SymEngine.jl and make sure existing tests don't break.

6. Change the version in https://github.com/symengine/SymEngineBuilder/blob/v0.3.0-3/build_tarballs.jl#L7 to make sure cross-compiling to different architectures work.(Maybe we should do this in symengine master)

7. If no regressions, tag the release on github and do 3.