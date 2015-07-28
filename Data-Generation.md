Routing Table Generation
------------------------

In order to be able to evaluate the algorithms on a scale that is comparable to the global internet traffic, we need to perform experiments and this urges the question of creating routing tables of similar scale.

For our purpose of experimentation, we synthetically generate the data that are of the same scale as that in core routers of the current Internet. In order to get started:

* To compile and run the code:

    First install GNU Scientific Library (GSL) and GNU Multiple Precision Arithmetic Library (GMP).
  
    chmod +x generate.sh
    ./generate.sh
  
    The entrire time for generation of all the tables is about an hour on an Intel-i7 processor with 8 GB of RAM running Ubuntu 14.04.

* In total we create 17 tables i.e each table containing 2<sup>i</sup> entries where i lies in the range of 4 to 20. Thus we have tables ranging from 16 entries to ~1.048 million entries.

* The prefix length and the prefixes of each length are all uniformly distributed. We are aware of this strong assumption and will soon replace the distribution of prefix lengths using a suitable probability distribution function.

* The number of unique nexthops in each table is taken as a function of the size of the table i.e 2<sup>i/2</sup> where the i/2 is integer for table of size 2<sup>i</sup>.

NOTE: Any suggestion or help regarding ideas or code improvement for efficiency and to decrease the time of data generation is welcome.