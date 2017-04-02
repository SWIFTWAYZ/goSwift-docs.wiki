# Entity Relationship Diagrams 

## User

All entities linked/related to the user entity.

![user-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-user.bmp)

* User represents a profile
* User can be a driver, passenger or an admin. (User_roles)
* User have an account and account have can have one or many transactions
* User have one or many trips

## Map

All entities that represent a map/trip that a user can take.

![map-erd](https://github.com/SWIFTWAYZ/goSwift-docs/blob/master/erd/images/erd-map.bmp)

* Country have one or many province(s)/state(s)
* Each province/state has one or more city(s) 
* Each city have rates associated to it
* One City have one or more suburb(s) 