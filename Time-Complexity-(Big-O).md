# Time Complexity (Big O)

# What is Big-O Notation?

- **************Big-O Notation************** — Metric for determining an algorithm’s efficiency that describes the upper bound of the function running time
    - Worst-case running time
    - [Big O Cheat Sheet](https://www.bigocheatsheet.com/)
- ********Technical Definition:********
    
    > Let `g` and `f` be functions from the set of natural numbers to itself. The function `f` is said to be `O(g)`, if there is a constant `c > 0` and a natural number `n0`, such that `f(n) <= cg(n)` for all `n >= n0`.
    > 
    
    ![Big O Definition](https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/1-big-o/big-o-definition.png)
    
- Examples:
    - Constant — `O(1)`
    - Linear — `O(N)` (Proportional)
    - Quadratic — `O(N^2)` (Loop within loop)
    - Logarithmic — `O(logn)` (Divide and conquer)
    
    ![Big O Comparisons](https://github.com/uzaaaiiir/dsa-javascript/blob/main/img/1-big-o/big-o-comparisons.png)