One of the top cited papers in our field - with 6900 citations on Google Scholar at the time of writing - is a *four-page* TACAS'08 *tool paper* by 
Leonardo De Moura and Nikolaj Bjørner, entitled [Z3: An efficient SMT solver](https://link.springer.com/chapter/10.1007/978-3-540-78800-3_24). I myself have added a dozen or so citations to this count: the vast majority of tools I've built or contributed to have been standing on shoulders of the giant that is Z3.

In the past 20 years, SAT and SMT solvers evolved from a niche topic in automated reasoning to [the workhorse and the hammer](https://twitter.com/polikarn/status/1131595041045008385) of programming languages and formal methods. These solvers power everything from [program analysis](https://klee.github.io/) and [verification](https://github.com/dafny-lang/dafny), to [program synthesis](https://link.springer.com/article/10.1007%2Fs10009-012-0249-7) and [optimization](https://github.com/google/souper), to more innovative applications like [network configuration synthesis](todo), [biological modeling](todo), and [architecture](todo).

## What are SAT and SMT solvers?

SAT stands for this. Can solver constraints over boolean variables. SMT stands for that. Can solve constraints over other types of variables and using operations from theories.

How they work is fascinating (give link), but we are not going to discuss this here.

Popular solvers are Z3, CVC4, Yices, Boolector. Share a common format: SMT-Lib. In addition, each solver has a set of language bindings, which makes communicating with a solver faster and more convenient. There's also a competition. In the rest of this blog I will use Z3 through its Python bindings because they are very nice.

### SMT solvers for PL tasks

In the rest of the post I want to focus on how to use SMT solvers for three common PL tasks of increasing complexity: constraint programming, program verification, and program synthesis. There are great more general and comprehensive Z3 tutorials [here](https://rise4fun.com/z3/tutorial) and [here](https://github.com/philzook58/z3_tutorial_2020).

To keep this manageable, we will apply this to a single programming problem: array partitioning.


### Problem: Array Partitioning

<img src="https://github.com/nadia-polikarpova/smt-talk/blob/master/img/partition-8.png" height=150>


<img src="https://github.com/nadia-polikarpova/smt-talk/blob/master/img/partition-10-wrong.png" height=150>

<img src="https://github.com/nadia-polikarpova/smt-talk/blob/master/img/partition-10-correct.png" height=150>
