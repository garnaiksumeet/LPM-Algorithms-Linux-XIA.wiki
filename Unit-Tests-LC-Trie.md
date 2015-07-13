LC-Trie Unit Test
-----------------

* All tests except test-binsearch.c and test-isprefix.c can be checked by running the unit-test.sh

* test-binsearch.c

  After compilation run ./executable_file test-binsearch.inp test-bisearch-search
  
  The test-binsearch.inp is the sorted table and the XIDs in test-binsearch-search are searched within the table test-binsearch.inp
  
  The output is "n" integers where "n" is the number of XIDs in test-binsearch-search and each integer corresponds to whether the corresponding XID in test-binsearch-search exists or not. Each inetger output is either -1 or a positive number that represents the index of the XID.

* test-isprefix.c

  After compilation run ./executable_file test-isprefix-table-1 test-isprefix-table-2
  
  The funtion checks if the XID entry in each row of test-isprefix-table-1 is a prefix of corresponding XID entry of test-isprefix-table-2
  
  The output is "n" integers (0 or 1) where "n" is the number of rows in each file. The number of rows in both files must be same. Value 1 means the XID entry in first file is prefix of XID entry in second file.