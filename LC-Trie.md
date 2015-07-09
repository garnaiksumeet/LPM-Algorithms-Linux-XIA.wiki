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