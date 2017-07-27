## REST API
Tracking page for OpenChirp Software Stack development. The acronym CRUD is used in the following sections and it stands for Create, Read, Update, Delete.

### Location
- [x] CRUD on location.
- [x] Get devices at a location
- [x] Get gateways at a location.
- [x] Check to not allow deletion of non-empty locations.
- [x] Validation in create/update request ( For example, creating a location with name "root" should not be allowed)

### Device
- [x] CRUD on device.
- [x] Create/List/Delete transducers on a device.
- [x] Publish to a transducer.

### Device Template
- [x] Create a device template from an existing device.
- [x] List/Read/Delete a device template.
- [x] Create a new device using a template.

### Commands
- [x] Create/List/Delete commands.
- [x] Execute a command.
- [x] Public link for commands.

### Gateway
- [x] CRUD on gateway.
- [x] Get all devices linked to a gateway.

### Service
- [x] CRUD on service.
- [x] Add/Update/Remove a device on a service. ( This includes publishing to the service's topic so it is notified immediately).
- [x] Get all devices linked to a service. (The output of this call includes the service specific config.)
- [x] Notify service of changes to its properties.

### User
- [x] Create a user in database for every signup using a google account.
- [x] Save owner for each resource created.
- [x] API to get a user's devices, services, locations with a search by name option.

### Group
- [x] Create/Delete group.
- [x] Add users to group with configurable write access. User with write access to group can add other users to group. 
- [x] Remove users from group.

### Timeseries Database
- [x] Service that stores transducer data to TSDB.
- [x] REST API for reading last value of any device-transducer.
- [x] REST API that returns time series data for visualization, dump csv.

## Authentication
- [x] Allow Google-signin for end-user.
- [x] Basic auth for services/devices for REST and MQTT( Users that will use REST API programatically.)
- [x] REST API to manage credentials(for REST and MQTT) for devices/services/users.

## Access Control
- [x] Any user with google account has read access but nobody has write access unless they are added to developer group.
- [x] REST API for users with ADMIN role to add/remove users from groups.
- [ ] Device Level access control.
- [ ] Service level access control.


## Dashboard
- [x] Shortcuts.
- [ ] Favorites
- [ ] Recently added devices.

## Visualization
- [x] Script to generate graph for any device-transducer.
- [x] Embed graphs on website.

## Test Suite
- [ ] Write unit tests

## IFTTT Framework

## Database ( MongoDB)
- [ ] Setup automatic backups.
- [x] Restrict connection to localhost.

## Monitoring
- [ ] Setup monitoring of all required components (node , mongodb, influxdb, redis, rabbitmq, services).

## Logging
- [x] Log all HTTP requests with userId and timestamp.
- [ ] Setup alerts for exceptions.
- [x] Log file rotation and archiving.





