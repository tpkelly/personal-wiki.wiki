* [Coursera page: Intro to Scala](https://class.coursera.org/progfun-005/assignment)
* [Coursera page: Principles of Reactive Programming](https://www.coursera.org/course/reactive)

## Monad Laws

* Associativity: ```(m flatMap f) flatMap g == m flatMap (x => f(x) flatMap g)```
* Left Unit: ```unit(x) flatMap f == f(x)```
* Right unit: ```m flatMap unit == m```