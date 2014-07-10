Owners represent libraries and organizations that are using the Location Service application. Each library and organization using the Location Service must have its own Owner object in the system. All the other information stored in the system is connected to the Owner object. Adding a new organization to the system is done by creating a new Owner object for the organization. **NB!** Only users that belong to the ADMIN group are allowed to add, update or delete owners.

#### Owner code

Each owner has a unique **owner code** that is passed as a [[URL parameter|Deployment#librarys-search-interface]] when searching information from the service. Owner code is given when a new owner object is created and it can be modified afterwards. 

#### Locating strategy

Each owner has a **Locating strategy** setting that defines the strategy how requests received by Location Service Endpoint are processed. Currently there are four different strategies available:

* Basic
* Simple
* Index (_default_)
* Index interval
* Index external

It's recommended to use **Index interval** or **Index external** strategy as they are the newest and fastest ones, and they both support [[letter ranges|Locations#11-letter-ranges]]. The difference between the two strategies is that **Index interval** uses the database only, while **Index external** uses the combination of Solr index and the database.

#### Other settings

Other settings related to owners are described in detail in the [[settings|Settings]] section.
