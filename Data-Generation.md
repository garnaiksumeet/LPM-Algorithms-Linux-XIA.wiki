Routing Table Generation
------------------------

In order to be able to evaluate the algorithms on a scale that is comparable to the global internet traffic, we need to perform experiments and this urges the question of creating routing tables of similar scale.

For our purpose of experimentation, we synthetically generate the data that are of the same scale as that in core routers of the current Internet. In order to get started:

* To be able to use this data generation module in your program:

    1. First install [GNU Scientific Library](http://www.gnu.org/software/gsl/) (GSL).

    2. Include the header file `generate_fibs.h` in your program.
    
    3. The module expects seeds of the type `uint32_t`. We strongly suggest to use the `seeds` file in [net-eval](https://github.com/AltraMayor/net-eval/blob/master/seeds).
    
    4. Every call to `table_dist()` consumes 3 consecutive seeds from index passed in the `low` parameter. Plan your experiments accordingly.
    
    5. For printing the table use `print_table()`. The FIB is written into a file with the name `$i.table` where i is the parameter `prexp`. The value of `prexp` is logically expected to be same as `tablexp` in `table_dist()`.

    6. For compiling, simply compile the `generate-data.c` with `-c` option in gcc.

    7. While linking the `generate-data.o` into an executable file use the options `-lgsl -lgslcblas` with gcc.

* The prefix length and the prefixes of each length are all uniformly distributed. We are aware of this strong assumption and will soon replace the distribution of prefix lengths using a suitable probability distribution function.

`NOTE: Any suggestion or help regarding ideas or code improvement is welcome`.
