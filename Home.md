# Math Challenges 
## Finding the maximum sum, which is prime and is composed of a series of prime numbers.
### problem description
What is the maximum prime number that is a sum of other prime numbers (without redundancy)?
Before jumping into a solution, I wanted to clarify to myself a couple of matters:
1. What is the input for the challenge? This process can generate an infinite loop. How can we make the problem computable in a restricted time?
2. What is the output?
3. Do we use a database? How does it affect on the solution?
So in order to simplify the puzzle, in my solution, the input is the serial number of the prime number. 
That means that for a given integer n, the given answer would be the maximum prime sum of 2,3, ... nth prime number.
Also, my solution is without a database, but a database which contains a table of prime number can reduce the number of calculations in execution the algorithm.
### solution approach
Firstly, the wrong approach, that I've thought about is putting all the prime numbers in a complete graph and finding the maximum path that the nodes' sum is prime. After a quick search online I've found that it's an NP-hard problem.
The second approach is to maintain a list of all the sums that are created. Each time adding the new prime number to the existing sums list.
e.g
primes              sums list                                                        max sum prime
2                    0,2                                                             2
2,3                  0,2,3,5                                                         5
2,3,5                0,2,3,5,7,8,10                                                  7
2,3,5,7              0,2,3,5,7,8,10,9,12,14,15,17                                    17
2,3,5,7,11           0,2,3,5,7,8,10,9,12,14,15,17,11,13,16,18,21,20,23,25,26,28      23

The problem with this approach is that it consumes a lot of memory for the sums list. The list may be maintained on a database.

### solution programming language and environment
I've chosen to write the solution in java, and Eclipse as the IDE.

### solution testing
I've used JUnit testing in order to compose unit tests.








   





