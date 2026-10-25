## Supported Java versions

* nFlow \>= 10.0.0
  * Java 27
  * Java 25
  * Java 21
  * Java 17
* nFlow \>= 9.0.0
  * Java 21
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
  * 18 (tested with Java 25)
  * 15 (tested with Java 17)
  * Other versions >= 11 should work too
* MariaDB
  * 12.3 (tested with Java 25)
  * 10.6 (tested with Java 17)
  * Other versions >= 10.3 should work too
* MySQL
  * 26.10 (tested with Java 25)
  * 8.4 (tested with Java 17)
  * Other versions >= 5.7 should work too
* Microsoft SQL Server
  * 2025-latest (tested with Java 25)
  * 2019-latest (tested with Java 17)
* DB2 (luw)
  * 12.1.5 (tested with Java 25)
  * 11.5.5.1 (tested with Java 17)
* Oracle
  * 23.26.1 (tested with Java 25)
  * 18 (tested with Java 17)
* H2
  * 2.5 or newer (tested with Java 25 and 17)
  * For integration testing only

### Not covered by CI (best effort support)

* Galera (possible to get it working, requires some configuration)
