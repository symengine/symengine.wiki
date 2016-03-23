##Getting Started (to be done once)

* Clone the repository
```
git clone git@github.com:symengine/symengine.git
```
* Fork `symengine/symengine` to `user/symengine`
* Set your remotes
```
git remote add origin git@github.com:symengine/symengine.git
git remote add myfork git@github.com:user/symengine.git
```
* Install clang-format  on your system

Linux  : `sudo apt-get install clang-format-3.7`

Mac OS : `brew install clang-format`

##Starting on a new feature/bug-fix (to be done for each PR)
* Switch branch to master and get the latest master from symengine/symengine
```
git checkout master
git pull origin master
```
* Create a new branch to add your feature/bug-fix
```
git checkout -b myfeaturebranch
```
* All your work will now be done on this branch.

##Commiting code (to be done before EACH commit)
* After making the necessary changes for you feature, make and test
```
cmake . (with optional parameters)
make
ctest
```

* Run the code formatting script to stick to the code format of the repository
```
./bin/test_format_local.sh
```
* Make sure the tests and code is formatted before committing

##After committing changes
* Once all your code has been committed, you need to create a PR
```
git push myfork myfeaturebranch
```
* Goto symengine/symengine and create a PR from user/myfeaturebranch to symengine/master

##New commits after sending in the PR
* If you need to make changes to your PR, just commit the changes (while following the above rules) and just push it to the new branch at your own remote. The PR will be automatically updated.
* If your build fails only due to styling issues, or a trivial mistake, do not add another commit. Instead amend the last commit. You need to send in a force push, if you've changed already existing commits.
```
git push -f myfork myfeaturebranch
```