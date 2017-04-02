# Entity Relationship Diagrams 

An ERD depicts entities, objects, events of interest, and the relationships among them. Relationships between entities are said to have “cardinality”, meaning how many instances of each entity* participate in the relationship.

## User

All entities linked/related to the user entity.

![user-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-user.bmp)

* User represents a profile.
* User can be a driver, passenger or an admin. (User_roles).
* User have an account and account have can have one or many transactions.
* User have one or many trips.
* Many users can share a trip.

## Vehicle

All entities related to vehicle

![vehicle-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-vehicle.bmp)

* A vehicle owner is a system user.
* A vehicle owner can be a driver.
* Vehicle owner can have one or many vehicles.
* A vehicle should have documents. 
* Vehicle should have one driver.
* Vehicle drive should have one or many documents 

## Map

All entities that represent a map/trip that a user can take.

![map-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-map.bmp)

* Country have one or many province(s)/state(s)
* Each province/state has one or more city(s) 
* Each city have rates associated to it
* One City have one or more suburb(s) 

## Trip

All entities related to trip

![trip-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-trip.bmp)

* One or More users can share a trip.
* One trip can have one or more rates.
* Trip rates are calculated base on the city rate.
