## Supported Java versions

* nFlow \>= 8.0.0
  * Java 17
  * Java 11
* nFlow 4.0.0–7.x.x
  * Java 11
  * Java 8
* nFlow < 4.0.0
  * Java 8
  * Java 7

## Supported database engine versions

### Covered by CI

* PostgreSQL
  * 14 (CI tested)
  * 10 (CI tested)
  * Other versions >= 10 should work too
* MariaDB
  * 10.7 (CI tested)
  * 10.2 (CI tested)
  * Other versions >= 10.2 should work too
* MySQL
  * 8.0 (CI tested)
  * 5.7 (CI tested)
  * Other versions >= 5.7 should work too
* H2
  * For integration testing only

### Not covered by CI (best effort support)

* SQL Server
  * CI tests temporarily disabled
* Oracle
  * No CI tests available
* Galera
  * Possible to get working via configuration, no CI tests available
