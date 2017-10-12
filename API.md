# Objects

## Trip

**id** _integer_

**set_name** _string_ name of the set to which this Trip belongs.

**origin** _Place_

**destination** _Place_

**approved** _boolean_, has this entire trip been approved? True/False/Null

**request_url** _string_ url sent to OTP.

**itineraries** _[Itinerary]_ an array of itinerary objects.

## Place

**lat** _decimal_

**lng** _decimal_

**description** _string_

**approved** _boolean_ has this place been approved? True/False/Null

## Itinerary

**id**

**approved** _boolean_ has this itinerary been approved? True/False/Null

**raw** _text_ Raw response from OTP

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


