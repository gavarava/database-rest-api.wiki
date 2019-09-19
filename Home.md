Welcome to the database-rest-api wiki!
<br> The Database Rest API acts like a proxy between various services that require access to Data from a Database.

> **Why a separate service to read data from a database instead of having its own data store ?**
<br> Using such a service is advantageous in a situation where you need many services to have read only access to a lot of data from one or many different databases. It would be cumbersome as well as redundant to have all of those services implement database connectivity, connection pooling etc.

### Role of the Database Rest API in a distributed system
### Components of inside the Database Rest API