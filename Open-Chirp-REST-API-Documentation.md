
# Resources
## Location 
Field | Type | Required| Description 
------|------|---------|--------------
_id  | UUID  | -     | Unique ID of every location. Auto-generated. 
name | String | True | Name of location, example Floor1
geoLoc| {latitude:"" , longitude:""}| False | Latitude and Longitude of this location. It is recommended that geolocation be added for all buildings
test | Boolean | False | This should be set to true if the location is a test/dummy location. Test locations are not visible in tree.
## Gateway
Field | Type | Required| Description 
------|------|---------|--------------
_id  | UUID  | -     | Unique ID of every location. Auto-generated. 
name | String | Yes | Name of gateway.
type | Enum| Yes | Type of gateway. Valid values are LORA, ZIGBEE, FIREFLY.
location_id | UUID| -| Location of gateway. This could be either a static entry 
pubsub.protocol |Enum | Yes|
pubsub.destination |String|-  | 

## Device
Field | Type | Required| Description 
------|------|---------|--------------
## Service
## User
# API

# Examples
