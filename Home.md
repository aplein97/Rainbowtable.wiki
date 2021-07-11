Welcome to the Rainbowtable wiki!

# Task distribution

* Jasper: implementation of the rainbowtable logic in python
* Marvin: port of python implementation to rust
* Alexander: reduction function, initial wordlist
* Max: reduction function
* Alexandra: test for successful preimage retrieval

# Solving the task

The focus lied on the 3 parameters chain length, number of chains and k (k-prefix weakened hash function).
Chain length and number of chains influence the total time it takes to generate the rainbowtable and to launch an "attack".
While the generation time grows linear with the number of rows, it grows exponential with the number of iterations.
