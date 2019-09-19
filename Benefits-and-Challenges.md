### Advantages
* Services which require read only data don't need to worry about Database Connectivity and Drivers
* Flexibility to switch Database providers without affecting the services which require read only data
* Externalized Caching could be provided
* Simplifies exercising access control over who sees what data by having only one way to read data

### Challenges
* Domain knowledge of the consumer could seep into the Database Rest Api
* Data Model of the consumer services becomes tightly coupled with the Database Rest Api
* Data served by the Database Rest Api becomes locked into a specific vendor of the database