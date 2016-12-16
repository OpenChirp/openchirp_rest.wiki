
# Resources
## Location 
Field | Type | Required| Description 
------|------|---------|--------------
_id  | UUID  | -     | Unique ID of every location. ID is auto-generated and returned in response to the create request.
**name**| String | True | Name of location, example Floor1.
**geoLoc**| {latitude:"" , longitude:""}| False | Latitude and Longitude of this location. It is recommended that geolocation be added for all buildings.
**test** | Boolean | False | This should be set to true if the location is a test/dummy location. Test locations are not visible in the location tree on the website.
children | Array | - | Child locations. 
## Gateway
Field | Type | Required| Description 
------|------|---------|--------------
_id  | UUID  | -     | Unique ID of every gateway. ID is auto-generated and returned in response to the create request.
name | String | Yes | Name of gateway.
type | Enum| Yes | Type of gateway. Valid values are LORA, ZIGBEE.
location_id | UUID| -| Location of gateway. 
pubsub.protocol |Enum | Yes| Protocol used for pubsub. Supported values for now are MQTT and XMPP.
pubsub.destination |String|-  | MQTT topic or xmpp node.

## Device
Field | Type | Required| Description 
------|------|---------|--------------
## Service
## User
# API

# Examples
