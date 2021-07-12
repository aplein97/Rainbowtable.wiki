Welcome to the Rainbowtable wiki!

# Task distribution

* Jasper: implementation of the rainbowtable logic in Python, debugging and testing
* Marvin: port of python implementation to Rust, debugging and testing
* Alexander: reduction function, initial wordlist
* Max: reduction function
* Alexandra: test for successful preimage retrieval, debugging and testing, extended wordlist

# Solving the task

The focus lied on the 3 parameters chain length, number of chains and k (k-prefix weakened hash function).

Chain length and number of chains influence the total time it takes to generate the rainbowtable and to launch an "attack". k depends on the number of plaintexts stored in the rainbowtable. A high number of plaintexts makes it possible to increase k. 
While the generation time grows linear with the number of rows and iterations, the number of iterations has a bigger impact.
Because of the chosen reduction function, k cannot be smaller than 32 bit or else there will be too many chain merges (>50%). Thus, the decision was made to port Jasper's implementation of the rainbow table to Rust to optimize the runtime to achieve better computation times and therefore be able to build a bigger rainbowtable.

The results and further details on the results are listed in the final presentation.
