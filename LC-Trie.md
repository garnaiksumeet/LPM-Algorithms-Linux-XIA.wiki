LC-Trie
-------

LC-Trie is a modified trie, a data structure to enable faster lookups. It uses a
combination of path and level compression to have faster lookups than simple
trie structures. Read the
[review](https://drive.google.com/open?id=0B6kfAVZ-_RjJY3lqc29UVWF1cjg&authuser=0)
and the
[paper](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=772439&tag=1) for
more details on LC-Trie.

The implementation is as follows:

* The program begins its execution with the main() in [main](http://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/main.c) file.
* It first calls the readentries() in the same file to read the routing table entries into a simple data structure called entry_t.
* The next major operation is to build the trie and related data structures and this is performed by calling buildrouttable() in [build_table](http://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/build_table.c) file.
* The buildrouttable() first creates the next-hop table by calling nexthoptable() in the same file.
* It next sorts the routing entries in entry_t structure.
* The next set of operations are to create temporary structures for base vectors, prefix vectors and have appropriate links to next-hop table created earlier.
* The final major operation of creating the trie is carried out by build() located in the same file and described in the paper with pseudocode.
* All the above data structure i.e namely prefix vector, next-hop table, base and trie structure put into a single structure called routtable_t.
* The control is returned back to the main function and the evaluation is performed by run(). It performs lookup based on random data generated using the table in main().
* The final operation is to destroy the data structures created and is carried out by disposerouttable() in [destroy_table](https://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/destroy_table.c) file.
* All the structure and macros are defined in the file [lc_trie.h](https://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/lc_trie.h).
* XIDs are represented as a structure consisting of an array of five words, each word being 32-bits. Words are actually unsigned integers that was initially used to represent the IPv4 addresses and each node. Currently we are also using 32-bits to represent each node. Refer to the [review](https://drive.google.com/open?id=0B6kfAVZ-_RjJY3lqc29UVWF1cjg&authuser=0) and [paper](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=772439&tag=1) for reasons of choosing 32-bits as the size of the node