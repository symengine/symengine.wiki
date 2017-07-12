# GSoC 2017 Solvers
* Student: Ranjith Kumar
* Mentors: [Sumith Kulal](https://github.com/Sumith1896), [Srajan Garg](https://github.com/srajangarg), [Shivam Vats](https://github.com/shivamvats), [Nishant Nikhil](https://github.com/nishnik) and [Amit Kumar](https://github.com/aktech/)
* Github: [ranjithkumar007](https://github.com/ranjithkumar007)
* Blog Link  : [Link](https://ranjithkumar007.github.io/)
* PR(s) : https://github.com/symengine/symengine/pulls/ranjithkumar007

## Progress

| Week # | Goals | Blog Post | Status/PR Links (if any) |
| ---------- | --------------- | ----- | ---------- |
| Community Bonding | FLINT wrappers for factorisation | [blog](https://ranjithkumar007.github.io/2017/05/25/Community-Bonding-Period/) | [#1274](https://github.com/symengine/symengine/pull/1274)[#1275](https://github.com/symengine/symengine/pull/1275) [#1258](https://github.com/symengine/symengine/pull/1258)
| Week 1 | Complement, set_intersection and set_complement | [blog](https://ranjithkumar007.github.io/2017/06/05/Improve-Sets-Module-The-Beginning/) | [#1281](https://github.com/symengine/symengine/pull/1281/) | 
| Week 2 | ConditionSet, ImageSet | [blog](https://ranjithkumar007.github.io/2017/06/13/Improve-Sets-Module-Part-II/) | [#1291](https://github.com/symengine/symengine/pull/1291), [#1293](https://github.com/symengine/symengine/pull/1293)
| Week 3| Improvements in ConditionSet | [blog](https://ranjithkumar007.github.io/2017/06/20/Solvers/) | [#1291](https://github.com/symengine/symengine/pull/1291)
| Week 4, 5 | Polynomial Solvers | [blog](https://ranjithkumar007.github.io/2017/07/03/Solvers-Part-II/) | [#1296](https://github.com/symengine/symengine/pull/1296), [#1301](https://github.com/symengine/symengine/pull/1301)
|Week 6 | Trigonometric Solvers | [blog](https://ranjithkumar007.github.io/2017/07/11/Trigonometric-Solvers/) | [#1305](https://github.com/symengine/symengine/pull/1305), [#1304](https://github.com/symengine/symengine/pull/1304)


###### Minutes of Meeting:

### Meeting #01
* Date: 4th May, 2017
* Time: 10:30 AM - 11:20 AM (IST)
* Attendees: Amit Kumar, Sumith Kulal, Isuru Fernando and Ranjith Kumar

  - Review of the work till now
  - Discussion on the priority of implementing factorisation of cyclotomic polynomials. Finalised to push this work to later part of GSoC (after we are done with polynomial and trigonometric solvers).
  - ReThink on whether or not to implement `ConditionSet`
  - Setting up a progress report.

* Goals:
  - Get this [#1281](https://github.com/symengine/symengine/pull/1281) PR merged in.
  - Figure out the neccessity of `ConditionSet` and start working on `ImageSet`
  
Pull Requests ready for a review: 
  - [#1281](https://github.com/symengine/symengine/pull/1281)

### Meeting #02
* Date: 11th May, 2017
* Time: 11:20 PM - 11:50 PM (IST)
* Attendees: Amit Kumar and Ranjith Kumar

  - Review of the work in this week
  - Discussion on whether or not to simplify `Contains` in `And`.
* Goals:
  - Get the two PRs merged in.
  - start working on lower degree polynomial solvers.

Pull Requests ready for a review: 
  - [#1291](https://github.com/symengine/symengine/pull/1291)
  - [#1293](https://github.com/symengine/symengine/pull/1293)
