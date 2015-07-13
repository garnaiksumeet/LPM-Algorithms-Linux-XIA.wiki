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

* XIDs are represented as a structure consisting of an array of unsigned chars.
  Since XIDs are 160-bits long, we use 20 such chars to represent each address.
  To understand how the XIDs are stored in the array, consider this:
  
  If the index of the array in each XID is considered as the memory location,
  then the XIDs are stored in a big-endian format i.e MSBs of the XIDs are
  stored in the smallest memory address.
  
  For example:
  
  The XID f0000000000000000000000000000000000000aa would be stored in the array (let the array be arr) of unsigned chars as
  
  arr[0] = 0xf0
  
  arr[1..18] = 0x00
  
  arr[19] = 0xaa
  
* The nodes in the LC-Trie are represented using a 64-bit unsigned integer.
  The 48-40 LSBs are used to represent the branching factor, 32-40 LSBs are used to
  represent the skip value of each node. The LSBs 0-31 are used to represent either the
  address of the left most child or the address of XID in the base vector.
  
* There are two structures used to represent the intermediate nodes in the process of
  building the level compressed trie. Please take a look at the header file [lc_trie.h](https://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/lc_trie.h)
  for details regarding the various data structures used.
  
* The base vectors, prefix vectors use structures that can be viewed in [lc_trie.h](https://github.com/sumefsp/LPM-Algorithms-Linux-XIA/blob/master/LC-Trie/lc_trie.h).

* This repository contains unit tests for most basic operations on XIDs. They can be
  viewed [here](https://github.com/sumefsp/LPM-Algorithms-Linux-XIA/tree/master/tests/LC-Trie).
  
* There is a tiny example of how the algorithm works on a data set. Please read this
  [blog post](https://researchgarnaik.wordpress.com/2015/07/11/lc-trie-example-update/)
  for details of the working of the code on that arbitrarily chosen tiny example data
  set.

* To compile and run the code:

  make
  ./lctrie [path to sample-example]