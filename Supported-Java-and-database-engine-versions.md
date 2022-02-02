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
  * 14 (tested with Java 17)
  * 10 (tested with Java 11)
  * Other versions >= 10 should work too
* MariaDB
  * 10.7 (tested with Java 17)
  * 10.2 (tested with Java 11)
  * Other versions >= 10.2 should work too
* MySQL
  * 8.0 (tested with Java 17)
  * 5.7 (tested with Java 11)
  * Other versions >= 5.7 should work too
* Microsoft SQL Server
  * 2019-latest (tested with Java 17)
  * 2017-latest (tested with Java 11)
* H2
  * 2.1 or newer (tested with Java 17 and 11)
  * For integration testing only

### Not covered by CI (best effort support)

* Oracle
* Galera (possible to get it working, requires some configuration)