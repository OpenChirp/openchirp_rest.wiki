### REST API
#### Location
- [x] CRUD on location resource. 
- [x] Get devices at a location
- [x] Get gateways at a location.
- [x] Add validation to create/update request for name, buildings should have geoLoc.

#### Device
#### Gateway
#### Device Template
#### Service
#### User
- [x] Save new user in database.
- [x] Save owner for each resource created.
- [x] API to get a user's devices, services, locations with a search by name option.


### MQTT Broker
- [ ] Setup MQTT plugin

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

### Database ( MongoDB)
- [ ] Setup automatic backups
- [x] Restrict connection to localhost
- [ ] DB health monitoring:  Number of read/write requests, CPU usage, uptime etc.

### Logging
- [ ] Log all HTTP requests with userId and timestamp
- [ ] Setup alerts for exceptions
- [ ] Log file rotation and archiving

### IFTTT Framework
