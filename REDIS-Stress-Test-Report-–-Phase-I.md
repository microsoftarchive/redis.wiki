# Scope
This report describes the test strategy and results of testing the completeness of REDIS DB Server implementation for Windows.
	
# Test Coverage
* Redis servers:
 * version 2.4
  * 32bit
  * 64bit
 * version 2.6
  * 32bit
  * 64bit
* All value types including:
 * Strings
 * Lists
 * Sets
 * Hashes
 * Sorted sets

* Client-server configurations:
 * 1 master - 0 slaves - 4 clients (4 clients per server)
