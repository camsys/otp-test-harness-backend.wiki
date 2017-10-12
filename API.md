# Objects

## Trip

**id** <integer>

**set_name** <string> name of the set to which this Trip belongs.

**origin** <Place>

**destination** <Place>

**approved** <boolean>, has this entire trip been approved? True/False/Null

**request_url** <string> url sent to OTP.

**itineraries** <[Itinerary]> an array of itinerary objects.

## Place

**lat**, <decimal>

**lng**, <decimal>

**description**, <string>

**approved**, <boolean> has this place been approved? True/False/Null

## Itinerary

**id**

**approved**, <boolean> has this itinerary been approved? True/False/Null

**raw**, <text> Raw response from OTP

# API Calls

## Post Trip
post /api/v1/trip/<id>

## Trip 
origin: 
approved: boolean
request_url:
origin (Approvable):
destination (Approvable):
itineraries(Approvable):

Get:
Trip_Id
Itinerary_Id


