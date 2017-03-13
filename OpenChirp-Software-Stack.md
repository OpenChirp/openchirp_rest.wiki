### REST API
CRUD is an acronym for Create, Read, Update, Delete
#### Location
- [x] CRUD on location resource. 
- [x] Get devices at a location
- [x] Get gateways at a location.
- [x] Validation to not allow deletion of non-empty locations.
- [ ] Validation to create/update request for name, buildings should have geoLoc.

#### Device
- [x] CRUD on device.
- [x] Add/Update/Delete transducers to device.
- [x] Publish to a transducer.

#### Device Template
- [ ] Create/Delete a device template.
- [ ] Create a new device using the template.

#### Gateway
- [x] CRUD on gateway resource.
- [x] Get all devices linked to a gateway.

#### Service
- [x] CRUD on service.
- [x] Add a device to a service. ( This includes publishing to the service's topic so it is notified immediately).
- [x] Remove a device from a service.
- [x] Get all devices linked to a service. (The output of this call includes the service specific config.)

#### User
- [x] Save new user in database.
- [x] Save owner for each resource created.
- [x] API to get a user's devices, services, locations with a search by name option.
- [ ] Save user's session info in Redis.


### Timeseries Database
- [ ] Service that stores transducer data to TSDB.
- [ ] REST API for reading last value of any device-transducer.
- [ ] REST API that returns time series data for visualization, dump csv.

### Authentication
- [x] Google oauth2 integration for REST API
- [ ] User/Password based auth for MQTT Broker.
- [ ] REST API to do CRUD operations on mqtt user/password. 

### Access Control
- [ ] GLOBAL_READ and GLOBAL_WRITE 
- [ ] Device Level access control
- [ ] REST API for users with ADMIN role to manage privileges for others. 

### MQTT Broker
- [ ] Use RabbitMQ's MQTT plugin( Mosquitto is used currently) .

### Database ( MongoDB)
- [ ] Setup automatic backups
- [x] Restrict connection to localhost
- [ ] DB health monitoring:  Number of read/write requests, CPU usage, uptime etc.

### Logging
- [ ] Log all HTTP requests with userId and timestamp
- [ ] Setup alerts for exceptions
- [ ] Log file rotation and archiving

### IFTTT Framework
