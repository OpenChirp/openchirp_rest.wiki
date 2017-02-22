### REST API
- [ ] Location
- [ ] Gateway
- [ ] Device
- [ ] Device Template
- [ ] Service
- [ ] User


### MQTT Broker
- [ ] Setup MQTT plugin


### Timeseries Database
- [ ] Service that stores transducer data to TSDB.
- [ ] REST API for reading last value of any device-transducer.
- [ ] REST API that returns time series data for visualization, dump csv.

### Authentication
- [ ] Google accounts for website/app authentication.
-- https://developers.google.com/identity/choose-auth
- [ ] User/Password based auth for MQTT Broker.
- [ ] REST API to do CRUD operations on mqtt user/password. 

### Access Control
- [ ] GLOBAL_READ and GLOBAL_WRITE 
- [ ] Device Level access control
- [ ] REST API for users with ADMIN role to manage privileges for others. 

### Database ( MongoDB)
- [ ] Setup automatic backups
- [ ] Restrict connection to localhost
- [ ] DB health monitoring:  Number of read/write requests, CPU usage, uptime etc.

### Logging
- [ ] Log all HTTP requests with userId and timestamp
- [ ] Setup alerts for exceptions
- [ ] Log file rotation and archiving

### IFTTT Framework
