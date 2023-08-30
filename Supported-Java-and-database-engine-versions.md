## Supported Java versions

* nFlow \>= 9.0.0
  * Java 20
  * Java 17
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
  * 15 (tested with Java 17)
  * 11 (tested with Java 11)
  * Other versions >= 11 should work too
* MariaDB
  * 10.10 (tested with Java 17)
  * 10.3 (tested with Java 11)
  * Other versions >= 10.3 should work too
* MySQL
  * 8.0 (tested with Java 17)
  * 5.7 (tested with Java 11)
  * Other versions >= 5.7 should work too
* Microsoft SQL Server
  * 2022-latest (tested with Java 17)
  * 2017-latest (tested with Java 11)
* DB2 (luw)
  * 11.5.8 (tested with Java 17)
  * 11.5.0 (tested with Java 11)
* Oracle
  * 21.3 (tested with Java 17)
  * 18.4 (tested with Java 11)
* H2
  * 2.1 or newer (tested with Java 17 and 11)
  * For integration testing only

### Not covered by CI (best effort support)

* Galera (possible to get it working, requires some configuration)