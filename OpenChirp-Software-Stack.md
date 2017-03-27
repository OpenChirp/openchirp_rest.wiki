## REST API
Tracking page for OpenChirp Software Stack development. The acronym CRUD is used in the following sections and it stands for Create, Read, Update, Delete.

### Location
- [x] CRUD on location.
- [x] Get devices at a location
- [x] Get gateways at a location.
- [x] Check to not allow deletion of non-empty locations.
- [ ] Validation in create/update request ( For example, creating a location with name "root" should not be allowed)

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

### Gateway
- [x] CRUD on gateway.
- [x] Get all devices linked to a gateway.

### Service
- [x] CRUD on service.
- [x] Add/Update/Remove a device on a service. ( This includes publishing to the service's topic so it is notified immediately).
- [x] Get all devices linked to a service. (The output of this call includes the service specific config.)
- [ ] Notify service of changes to its properties.

### User
- [x] Create a user in database for every signup using a google account.
- [x] Save owner for each resource created.
- [x] API to get a user's devices, services, locations with a search by name option.
- [ ] Save user's session info in Redis.


### Timeseries Database
- [ ] Service that stores transducer data to TSDB.
- [ ] REST API for reading last value of any device-transducer.
- [ ] REST API that returns time series data for visualization, dump csv.

## Authentication
- [x] Enabled google-signin for end-user.
- [ ] API Key or public-private key auth for services/gateways( Users that will use REST API programatically.)
- [ ] User/Password based auth  or possibly use the same public/private key from above for MQTT Broker.
- [ ] REST API to manage credentials(for REST and MQTT) for gateways/services.

## Access Control
- [ ] Any user with google account has read access but nobody has write access unless they are granted GLOBAL_WRITE role by an admin. 
- [ ] Device Level access control.
- [ ] REST API for users with ADMIN role to manage privileges for others. 

## MQTT Broker
- [ ] Use RabbitMQ's MQTT plugin( Mosquitto is used currently) .

## Database ( MongoDB)
- [ ] Setup automatic backups.
- [x] Restrict connection to localhost.

## Monitoring
- [ ] Setup monitoring of all required components (node , mongodb, influxdb, redis, rabbitmq, services).

## Logging
- [ ] Log all HTTP requests with userId and timestamp.
- [ ] Setup alerts for exceptions.
- [ ] Log file rotation and archiving.

## Dashboard
- [ ] Shortcuts.
- [ ] Recently added devices.

## Test Suite
- [ ] Write unit tests

## Visualization
## IFTTT Framework

